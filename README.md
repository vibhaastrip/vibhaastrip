### Hi, I'm Vibhaas Tripooraneni

Physics student working on quantitative finance: stochastic models, simulation and statistical testing. I replicate papers from first principles, validate against known answers before trusting real data, and report null results when that is what the data says.

**Selected projects**

- **[Rough volatility](https://github.com/vibhaastrip/rough_vol)**: replication of Gatheral, Jaisson & Rosenbaum (2014) on 25 years of index data. Estimated H = 0.091 for S&P 500 log-volatility (95% bootstrap CI [0.081, 0.126]), validated the estimator on simulated paths, and showed two classical long-memory tests give false positives on rough, memoryless data.
- **[HJM forward rates](https://github.com/vibhaastrip/hjm-forward-rates)**: Heath-Jarrow-Morton Monte Carlo, validated against the Hull-White closed form to relative error below 1e-6. A second volatility factor changes spread-option prices by 38 to 107% but has no detectable effect on caplets once total variance is matched.
- **[Market making](https://github.com/vibhaastrip/avellaneda-stoikov-market-making)**: Avellaneda-Stoikov quoting against four alternative strategies over 1,000 paired Monte Carlo runs. Risk aversion chosen on held-out seeds. Sharpe improves significantly (p = 0.0015) through lower variance, not higher average PnL.

**Tools:** Python (NumPy, pandas, SciPy, statsmodels, matplotlib, SQLAlchemy), Jupyter, pytest, Git

**Currently:** statistical arbitrage on real equity data with transaction costs and walk-forward testing.

[LinkedIn](https://www.linkedin.com/in/vibhaas-tripooraneni)

