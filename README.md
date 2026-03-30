# Algorithmic Stock Selector: Z-Score Filtering, Custom CAGR & Risk-Weighted Allocation

> An automated, end-to-end quantitative portfolio decision engine built on Microsoft Fabric. This pipeline extracts market data, applies institutional-grade statistical filtering to remove market noise, and autonomously constructs an optimized, minimum-variance portfolio visualized in Power BI.

---

## 🚀 The Core Philosophy: System Over Human Bias
This project transitions away from traditional "exploratory" BI dashboards. Instead of a human manually looking at charts to pick stocks, the **code makes the decisions**. By rejecting standard textbook financial formulas, this engine utilizes custom noise-adjusted metrics to eliminate emotional bias and "timing luck" from portfolio construction.

## 🧠 Key Differentiators & Custom Math

### 1. Noise-Adjusted CAGR (Solving Endpoint Bias)
Standard textbook CAGR relies on strict point-to-point data, making it highly vulnerable to timing risk (e.g., buying exactly at a market peak or selling during a flash crash). 
* **The Fix:** This engine calculates daily percentage returns and applies a **Z-Score filter (±3σ)** to aggressively strip out extreme market noise, fake circuits, and operator manipulation. 
* **Stable Growth:** It calculates the growth rate using the stabilized mean of the first and last years, representing the *true structural growth* of the asset rather than random daily volatility.

### 2. Algorithmic Asset Selection (Zero Human Intervention)
A raw list of stocks is fed into the engine, and it filters them down in under a minute using strict institutional criteria:
* **Alpha:** `> 0` (Must beat the expected CAPM return)
* **Sharpe Ratio:** `> 0.5` (Ensures optimal risk-adjusted performance)
* **Correlation:** `< 0.6` (Ensures the portfolio is actually diversified)
* **Beta:** `Between 0.5 and 1.0` (Defensive yet market-participating profile)

### 3. Automated Risk-Weighted Allocation
Once the optimal assets are isolated, the system allocates capital using an **Inverse Volatility (1/SD)** framework. Stocks with higher historical volatility receive proportionately lower weights, naturally creating a more resilient, minimum-variance portfolio.

---

## ⚙️ Architecture & Data Pipeline
1. **Data Ingestion:** Fetches historical pricing and benchmark indices via `yfinance` API.
2. **Transform (PySpark/Pandas):** Executes statistical cleaning, CAPM modeling, and matrix covariance calculations.
3. **Load (Delta Tables):** Cleaned, modeled data is pushed into Microsoft Fabric Delta Tables.
4. **Automation:** The pipeline is scheduled to run daily at **4:00 PM IST** (post-market close), ingesting the new daily candle and recalculating all metrics.
5. **Visualization:** Direct integration with **Power BI** for dynamic rendering of the Efficient Frontier and Capital Market Line (CML).

---

## 🗺️ Phase 2: The Future Roadmap (Deep Statistical Analysis)
The next iteration of this engine will incorporate a 25-year data horizon to stress-test the portfolio across multiple macroeconomic bull/bear cycles. Upcoming features include:

* **Normality Testing:** Implementing the **Anderson-Darling Test**, **Skewness**, and **Kurtosis** to determine if a stock's returns follow a normal distribution or possess dangerous "fat tails."
* **Advanced Risk Mitigation:** Calculating **Value at Risk (VaR)** and historical Maximum Drawdowns to identify a stock's true "pain threshold."
* **Visual Distributions:** Generating **QQ Plots** and **Histograms** to analyze the frequency and severity of extreme market events over two decades.

---
*Built for precision, scalability, and absolute quantitative discipline.*
