# ML Trading Strategies 📈🤖

[![Python](https://img.shields.io/badge/python-3.8%2B-blue)](https://www.python.org/)  
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)  
[![GitHub stars](https://img.shields.io/github/stars/yashchordiya07/ml-trading-strategies?style=social)](https://github.com/yashchordiya07/ml-trading-strategies/stargazers)

> A collection of machine learning-based trading strategies including **Asset Correlation**, **Markov Chain Models**, and **Transformer-based Time Series Forecasting** for financial markets.

---

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Data](#data)
- [Backtesting & Results](#backtesting--results)
- [Requirements](#requirements)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

---

## Overview
This repository implements multiple **ML-driven trading strategies** to predict market trends and optimize trading performance.  
The main goals are:

- Analyze **asset correlations** for better diversification.
- Predict **market state transitions** using **Markov chains**.
- Forecast prices using **Transformer-based deep learning models**.

These strategies can be used for **research, backtesting, and algorithmic trading**.

---

## Features

### 1️⃣ Asset Correlation Strategy
- Measures correlation between assets.
- Generates buy/sell signals based on correlation thresholds.
- Useful for **portfolio optimization** and **risk management**.

### 2️⃣ Markov Strategy
- Models market as discrete states (bull, bear, neutral) using **Markov chains**.
- Predicts next state probabilities for informed trading decisions.
- Works for intraday or swing trading.

### 3️⃣ Transformer-Based Strategy
- Uses **Transformers** for time-series forecasting.
- Predicts price movements, trends, and volatility.
- Captures **long-term dependencies** in market data.

---

## Project Structure
```
ml-trading-strategies/
│
├── data/                  # Historical OHLCV CSV files
├── notebooks/             # Jupyter notebooks for experimentation
├── scripts/               # Strategy implementation scripts
│   ├── asset_correlation_strategy.py
│   ├── markov_strategy.py
│   └── transformer_strategy.py
├── output/                # Backtesting results and plots
├── requirements.txt       # Python dependencies
└── README.md              # Project documentation
```

---

## Installation

1. Clone the repository:
```bash
git clone https://github.com/yashchordiya07/ml-trading-strategies.git
cd ml-trading-strategies
```

2. Create a Python virtual environment (recommended):
```bash
python -m venv venv
source venv/bin/activate   # Windows: venv\Scriptsctivate
```

3. Install required packages:
```bash
pip install -r requirements.txt
```

---

## Usage

1. Place your historical OHLCV data in the `data/` folder.
2. Run the strategy scripts:
```bash
python scripts/asset_correlation_strategy.py
python scripts/markov_strategy.py
python scripts/transformer_strategy.py
```
3. Check results in the `output/` folder.

---

## Data

- Historical market data is required (OHLCV format).
- Sources: Yahoo Finance, Alpha Vantage, Quandl, or local CSV files.
- Ensure data is clean, timestamped, and aligned for multi-asset analysis.

---

## Backtesting & Results

- Backtesting results, P&L charts, and performance metrics are stored in `output/`.
- Example of plots:

![Example Equity Curve](output/example_equity_curve.png)
![Example Correlation Heatmap](output/example_correlation_heatmap.png)

> Replace these images with your own backtesting visuals.

---

## Requirements
- Python 3.8+
- NumPy
- Pandas
- Scikit-learn
- PyTorch (for Transformers)
- Matplotlib / Seaborn

Install dependencies via:
```bash
pip install -r requirements.txt
```

---

## Contributing
Contributions are welcome! Steps:

1. Fork the repository  
2. Create a new branch: `git checkout -b feature-name`  
3. Make your changes and commit: `git commit -m "Add new strategy"`  
4. Push to your branch: `git push origin feature-name`  
5. Open a Pull Request  

---

## License
This project is licensed under the **MIT License**. See [LICENSE](LICENSE) for details.

---

## Contact
**Yash Chordiya**  
- GitHub: [yashchordiya07](https://github.com/yashchordiya07)  
- Email: yashchordiya@example.com  
