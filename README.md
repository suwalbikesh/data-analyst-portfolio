# 🛍️ Order Data Analysis — Kaggle Portfolio Project

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Pandas](https://img.shields.io/badge/Library-Pandas-green.svg)
![Matplotlib](https://img.shields.io/badge/Visualization-Matplotlib-orange.svg)
![Status](https://img.shields.io/badge/Status-Completed-success.svg)

## 📘 Project Overview

This project explores and analyzes a **List of Orders** dataset obtained from [Kaggle](https://www.kaggle.com/).  
It demonstrates a complete **data analytics workflow** using Python — from raw CSV inspection to data cleaning, exploratory analysis, and visualization — suitable for inclusion in a **data analytics / data science portfolio**.

---

## 🎯 Objectives

The key goals of this project are to:

1. **Load and inspect** raw order-level data.
2. **Clean and transform** the dataset (handle missing values, parse dates, create time-based features).
3. **Perform exploratory data analysis (EDA)** to understand customer, geographic, and temporal trends.
4. **Visualize key insights** — top customers, states, cities, and monthly order trends.
5. **Summarize findings and recommend next analytical steps.**

---

## 🧾 Dataset Description

**Filename:** `List of Orders.csv`  
**Source:** [Kaggle](https://www.kaggle.com/)  
**Records:** 560 total rows (≈500 valid after cleaning)

| Column Name   | Description |
|----------------|--------------|
| `Order ID`     | Unique identifier for each order |
| `Order Date`   | Date the order was placed (format: `DD-MM-YYYY`) |
| `CustomerName` | Name of the customer |
| `State`        | State of the customer |
| `City`         | City of the customer |

---

## 🧹 Data Cleaning & Preparation

Steps performed:

- Removed rows with missing **Order ID** or **Order Date**  
- Parsed `Order Date` using `pd.to_datetime(..., dayfirst=True)`  
- Created new time-based features:
  - `order_year`
  - `order_month`
  - `order_ym` (year-month period)
- Standardized column names to snake_case (`order_id`, `order_date`, etc.)

---

## 📊 Exploratory Data Analysis (EDA)

### 1️⃣ Overview / Summary Statistics
- **Total Orders:** ~500  
- **Unique Customers:** ~100–200  
- **Unique Cities:** ~40  
- **Unique States:** ~15  

### 2️⃣ Orders Over Time
- Monthly trend line showing order volume over time.  
- Highlights seasonal peaks and dips (possible promotions or demand cycles).

### 3️⃣ Top Customers, Cities, and States
- Identified **Top 10 Customers** with most orders.  
- Ranked **Top 10 States** and **Top 10 Cities** by order count.  
- These segments are strong candidates for marketing focus or logistics optimization.

### 4️⃣ Monthly Orders by State
- Multi-line chart comparing monthly orders among top 5 states.  
- Shows regional performance and seasonality differences.

---

## 📈 Visualizations

All visualizations were created using **Matplotlib**:

- 📅 *Orders per Month* line plot  
- 🗺️ *Top States by Orders* bar chart  
- 🏙️ *Top Cities by Orders* bar chart  
- 📊 *Monthly Orders by Top 5 States* multi-line plot

*(All plots are available inside the notebook.)*

---

## 🧩 Key Insights

- **Data Quality:** Minor missing values handled; all dates standardized.  
- **Geographic Trends:** Certain states/cities dominate total orders.  
- **Temporal Trends:** Orders fluctuate by month — possible seasonality.  
- **Customer Behavior:** A small number of repeat customers drive a large share of orders.

---

## 🚀 Next Steps

Future enhancements:

1. Add **order revenue or product data** for financial analysis.  
2. Conduct **RFM (Recency, Frequency, Monetary)** and **Customer Segmentation**.  
3. Visualize orders using geographic heatmaps or interactive dashboards (Plotly/Folium).  
4. Perform **Cohort or Retention analysis** to study repeat purchase behavior.

---

## 💼 Portfolio Use

You can add this notebook to your GitHub portfolio as:

```bash
data-portfolio-orders/
├── List of Orders.csv
├── Portfolio_Project_List_of_Orders.ipynb
├── README.md
