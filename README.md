# Financial Transaction & Customer Risk Analysis

## 📌 Project Overview
End-to-end Exploratory Data Analysis (EDA), customer segmentation, anomaly detection, and statistical hypothesis testing on banking transaction data (`800` records across `194` accounts) using Python.

## 🛠️ Technologies Used
- **Python** (Pandas, NumPy)
- **Data Visualization** (Matplotlib, Seaborn)
- **Statistical Analysis** (SciPy - Welch's T-Test & One-Way ANOVA)

## 🔍 Key Insights
- **Cash Flow Analysis:** Evaluated yearly & monthly Credit vs. Debit trends (2023–2024).
- **Risk & Anomaly Detection:** Identified **164 dormant accounts** (60+ days gap), **10 overdraft incidents**, and **26 suspicious records** via Z-Score (>3) & IQR methods.
- **Hypothesis Testing:** Validated balance patterns across volume and activity tiers using Welch's T-Test ($p = 0.6654$) and One-Way ANOVA ($p = 0.9461$).
