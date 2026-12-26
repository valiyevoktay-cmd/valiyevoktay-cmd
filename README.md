# Oktay Valiyev

Market microstructure, tick data, backtest auditing.

### [open-quant-sprint](https://github.com/valiyevoktay-cmd/open-quant-sprint)

Backtest and look-ahead audit for hourly strategies on 20 Binance USD-M perpetuals.

- Causality check: weights on truncated panels must match full-panel weights within 1e-9
- Net Sharpe at 5 bps on the full panel and on the last 30%, 1h lag test, block-bootstrap intervals
- SHA-256 code freeze, holdout run (864h), forward run (360h)
- 14 contributors, 32 merged PRs

### [nordic_void_engine](https://github.com/valiyevoktay-cmd/nordic_void_engine)

EUR/SEK and EUR/NOK top-of-book liquidity around central-bank rate decisions, 2014-2026.

- Dukascopy .bi5 parser, vectorized event detection
- Beta-Binomial and Gaussian mixture models in PyMC, PSIS-LOO comparison
- Paper: [SSRN 6771542](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6771542)

### [CaspianContagion](https://github.com/valiyevoktay-cmd/CaspianContagion)

Hawkes process on live Binance order flow.

- asyncio L2 WebSocket ingester
- MLE with L-BFGS-B, O(N) recursive log-likelihood
- Quoting halt in simulation at branching ratio >= 1

### [caspian-alpha](https://github.com/valiyevoktay-cmd/caspian-alpha-hft-microstructure-tracker)

Level 2 book reconstruction from the Binance depth stream.

- OFI, book imbalance, rolling z-scores
- Event-driven backtester, SQLite storage, Streamlit dashboard

### [nordic-close](https://github.com/valiyevoktay-cmd/nordic-close)

Multi-currency month-end close and consolidation engine.

- IAS 21 translation, intercompany elimination, bank reconciliation
- Integer minor units, REST API, 106 tests

### Stack

Python, NumPy, pandas, SciPy, PyMC, asyncio, SQLite, Docker, pytest

[SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6771542) / [LinkedIn](https://linkedin.com/in/oktay-valiyev-336bb5401)
