# edgar-cli

Typed, tested Python CLI that pulls SEC EDGAR filings and XBRL fundamentals for a ticker.

Goal (week 1): `edgar NVDA --years 5` prints company name, latest 10-K date, and 5 years of revenue and net income.

## Run
```bash
uv sync
uv run edgar
```
