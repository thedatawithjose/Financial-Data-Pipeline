# Financial Data Pipeline

[![CI](https://github.com/thedatawithjose/Financial-Data-Pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/thedatawithjose/Financial-Data-Pipeline/actions/workflows/ci.yml)
[![License MIT](https://img.shields.io/github/license/thedatawithjose/Financial-Data-Pipeline?style=flat-square)](LICENSE)

An ETL pipeline for crypto market data. It downloads OHLCV candles from Bybit, cleans and validates them, splits them chronologically into train and test sets, and saves everything as Parquet with a metadata file per dataset. Storing to PostgreSQL / TimescaleDB is optional.

## What it does

```
Bybit API ──► download ──► clean & validate ──► split ──► Parquet files + metadata JSON
                                                   └────► (optional) TimescaleDB / PostgreSQL
```

| Stage | Module | What happens |
|---|---|---|
| Extract | `providers/crypto/bybit_downloader.py` | Pages through Bybit's public kline endpoint for any symbol and timeframe. No API key needed. |
| Clean & validate | `processing/data_cleaner.py` | Lowercases columns, checks required OHLCV fields, converts timestamps to UTC and produces a validation report. A dataset that fails validation is not saved. |
| Normalize & resample | `processing/data_normalizer.py`, `processing/timeframe_aggregator.py` | Optional normalization and OHLCV resampling (1m to 1M). |
| Split | `processing/data_splitter.py` | Chronological train/test split (no shuffling, so the test set is always later than the training set), plus date-based and sliding-window splits. |
| Load | `pipelines/crypto_pipeline.py` | Writes `full`, `train` and `test` Parquet files and a metadata JSON with row count, date range, data-quality metrics and a SHA-256 of the file. |
| Indicators | `processing/technical_indicators.py` | SMA, EMA, RSI, MACD, Bollinger Bands, ATR, volume profile. |

## Quick start

Requires Python 3.11+.

```bash
git clone https://github.com/thedatawithjose/Financial-Data-Pipeline.git
cd Financial-Data-Pipeline
pip install -r requirements.txt

PYTHONPATH=src python run_pipeline.py
```

`run_pipeline.py` reads [`config/pipeline_config.json`](config/pipeline_config.json): 7 crypto pairs on timeframes from 5 minutes to 1 day, 2024-01-01 to 2025-01-01, with a 75/25 chronological split. Output goes to `data/processed/`. The script logs how many assets failed and exits with code 1 if any did.

Edit the config to change symbols, timeframes or dates. Valid timeframes: `1m 3m 5m 15m 30m 1h 2h 4h 6h 8h 12h 1d 3d 1w 1M`.

### Use it from Python

```python
from data_etl.pipelines.config_manager import PipelineConfig
from data_etl.pipelines.crypto_pipeline import CryptoPipeline

pipeline = CryptoPipeline(PipelineConfig().get())
result = pipeline.run_pipeline({
    "provider": "bybit",
    "symbol": "BTCUSDT",
    "timeframe": "1h",
    "start_date": "2024-06-01",
    "end_date": "2024-07-01",
    "save_files": True,
    "splits": {"train_test_split": {"test_size": 0.25, "method": "chronological"}},
})
print(result["success"], result["datasets"])   # e.g. True {'full': ..., 'train': ..., 'test': ...}
```

Run with `PYTHONPATH=src` or after `pip install -e .`.

## Optional: database storage

Set `"store_db": true` (TimescaleDB, table `ohlcv_data`) or `"store_postgresql": true` (table `market_data_clean`) in the config. Connection settings come from environment variables:

| Variable | Default |
|---|---|
| `DB_HOST` | `localhost` |
| `DB_PORT` | `5432` |
| `DB_NAME` | `exodus_data` |
| `DB_USER` | `postgres` |
| `DB_PASSWORD` | `your_password` |

`docker-compose up -d` starts a local TimescaleDB with database `financial_data` and password `postgres`, so set `DB_NAME=financial_data DB_PASSWORD=postgres` to use it. The database path is not covered by the automated tests.

## Tests and CI

```bash
PYTHONPATH=src pytest      # 29 unit tests, no network or database needed
ruff check . && black --check .
```

GitHub Actions runs ruff, black and pytest on every push and pull request.

## Project structure

```
src/data_etl/
  providers/crypto/   Bybit downloader, Binance provider
  processing/         cleaning, normalization, resampling, splits, indicators, metadata
  validation/         standalone validators
  storage/            TimescaleDB, PostgreSQL, metadata DB, schema SQL
  raw/                archiving, compression, backups
  pipelines/          CryptoPipeline and config
config/               pipeline_config.json
tests/                unit tests
notebooks/            exploratory notebooks
run_pipeline.py       batch entry point
```

## Limitations

- One live data source (Bybit). The Binance provider exists but is not wired into `CryptoPipeline`.
- Crypto only; no equities or derivatives yet.
- Bybit rate limits apply to long histories on small timeframes.
- Database storage is optional and not exercised by CI.

## License

MIT. See [LICENSE](LICENSE).
