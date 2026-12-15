# ✈️ U.S. Airline On-Time Performance Analysis & Forecasting

### 📊 Data Analytics | Flight Delays | Predictive Analytics | Interactive Dashboard

**Analyzing U.S. airline performance from January 2021 to June 2026 and forecasting future on-time performance.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-EA4C89?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-00B4D8?style=for-the-badge&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-7B2CBF?style=for-the-badge&logo=tableau&logoColor=white)
![Statistics](https://img.shields.io/badge/Statistics-20B486?style=for-the-badge)
![SARIMA](https://img.shields.io/badge/SARIMA-FF5C8A?style=for-the-badge)
![Forecasting](https://img.shields.io/badge/Forecasting-FFB703?style=for-the-badge)

---

## 🌟 Project Overview

Airline punctuality is an important factor in passenger satisfaction, operational efficiency, and transportation planning.

This project explores historical U.S. domestic flight performance to identify delay patterns, compare airline and airport performance, investigate the causes of disruptions, and forecast future on-time performance.

The analysis combines **large-scale data processing, exploratory data analysis, statistical methods, time-series forecasting, and Tableau visualization**.

### 📌 Project at a Glance

| Metric | Details |
|---|---|
| 🛫 Industry | Aviation & Transportation |
| 📅 Historical period | January 2021 – June 2026 |
| 📁 Data source | Bureau of Transportation Statistics (BTS) |
| 📊 Dataset size | Approximately 37.1 million flight records |
| 🗂️ Data collection | 66 monthly datasets |
| 💾 Raw data volume | Approximately 5 GB |
| 🔮 Forecast horizon | July 2026 – June 2027 |
| 🧰 Main tools | Python, Pandas, NumPy, Jupyter, Tableau |
| 🎯 Focus | On-time performance, flight delays, airport and route analysis, forecasting |

---

## 🎯 Project Objectives

The analysis addresses several important business questions:

1. How has U.S. airline punctuality changed between 2021 and 2026?
2. Which airlines demonstrate stronger on-time performance?
3. Which airports and routes experience the most significant delays?
4. What are the major causes of flight delays and cancellations?
5. How do seasonal and weather-related factors affect airline performance?
6. Can historical patterns help predict on-time performance over the following 12 months?

The goal is to turn complex aviation data into clear, actionable insights.

---

## 🗃️ Data Collection & Processing

### 📥 Data Source

The project uses publicly available U.S. domestic flight performance data from the **Bureau of Transportation Statistics (BTS)**.

Official source: https://www.transtats.bts.gov/

### 🧹 Data Preparation

The data preparation workflow includes:

- Downloading monthly flight datasets programmatically.
- Loading and processing large CSV files using Python and Pandas.
- Working with data in chunks to manage memory consumption.
- Selecting relevant columns for the analytical workflow.
- Cleaning and validating the data.
- Preparing analytical datasets for airline, airport, route, and delay analysis.
- Exporting processed CSV files for visualization and reporting.

**Note:** Large raw datasets and original monthly ZIP archives are not stored in this repository. Selected processed datasets are provided in the `data/` folder.

---

## 🔍 Exploratory Data Analysis (EDA)

Exploratory analysis was used to investigate patterns in airline punctuality and operational disruptions.

### 🛫 Airline Performance

Comparison of flight performance across reporting airlines, including on-time flights, delayed flights, cancellations, and diversions.

### 🏙️ Airport & Route Performance

Analysis of airport-level and route-level performance to identify locations and connections associated with higher delays.

### ⏰ Delay Analysis

Exploration of different delay categories:

- Carrier Delay
- Weather Delay
- NAS Delay
- Security Delay
- Late Aircraft Delay

### 📆 Seasonal Trends

Monthly and seasonal patterns were examined to understand how airline performance changes throughout the year.

---

## 🌦️ Weather Delays vs. On-Time Performance

One part of the project investigates the relationship between weather-related delays and airline punctuality.

![Weather Delay vs On-Time Performance](images/weather_delay_vs_ontime.png)

### 🔎 Key Finding

The monthly weather-delay analysis showed a strong negative correlation with on-time performance:

**Correlation coefficient: approximately −0.83**

This indicates that months with higher average weather-delay values tended to have lower average on-time performance in the analyzed dataset.

Correlation does not establish causation, but the result highlights an important relationship worth investigating.

---

## 🔮 Predictive Analytics & Forecasting

Historical airline performance was also used to develop a forecast for the following 12 months.

### 📈 Forecasting Methods

Three approaches were evaluated:

| Model | Description |
|---|---|
| Seasonal Naive | Baseline forecast using historical seasonal patterns |
| SARIMA | Seasonal autoregressive integrated moving average |
| Prophet | Time-series forecasting model for trend and seasonal patterns |

### 🏆 Selected Model: SARIMA

SARIMA was selected as the preferred model in the project's forecasting analysis.

The forecast covers:

**July 2026 – June 2027**

The objective is to estimate future on-time performance trends based on historical observations and seasonality.

Forecasts represent model estimates rather than guaranteed future outcomes.

---

## 📊 Interactive Tableau Dashboard

### 🖼️ Full Interactive Dashboard Preview

![U.S. Airline On-Time Performance Dashboard](images/Airline%20On-Time%20Performance%20Dashboard.png)

Tableau was used to communicate the analytical results through interactive visualizations.

The dashboard work covers:

- ✈️ Airline on-time performance
- 📊 Key performance indicators (KPIs)
- ⏱️ Delay trends
- 🌦️ Weather-related delays
- 🛬 Airport and route performance
- ❌ Cancellations and diversions
- 🔮 Forecasting results

---

### 🌐 Explore the Interactive Tableau Dashboard

Explore the full interactive dashboard on Tableau Public, including airline performance, flight delays, airport comparisons, and SARIMA forecasting.

👉 [View Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/zahra.ghaedian/viz/US_Airline_OnTime_Performance_Final_Dashboard/AirlineOn-TimePerformanceDashboard)


## 🛠️ Technical Skills & Methods

| Category | Tools & Techniques |
|---|---|
| 🐍 Programming | Python |
| 🧹 Data Manipulation | Pandas, NumPy |
| 📓 Development | Jupyter Notebook |
| 🔍 Data Analysis | EDA, aggregations, trend analysis |
| 📐 Statistics | Mean, median, correlation |
| 📊 Visualization | Tableau |
| 🔮 Forecasting | Seasonal Naive, SARIMA, Prophet |
| 💾 Data Formats | CSV, ZIP |
| 🔧 Version Control | Git, GitHub |

---

## 📂 Repository Structure

```text
airline-on-time-performance/
│
├── README.md
│
├── notebooks/
│   ├── README.md
│   └── airline_final_project.ipynb
│
├── data/
│   ├── README.md
│   ├── airline_kpi_summary.csv
│   ├── airline_ontime_performance.csv
│   ├── airline_cancellation_performance.csv
│   ├── airline_arrival_delay_performance.csv
│   ├── airline_delay_causes.csv
│   ├── airline_diversion_performance.csv
│   ├── airline_airport_performance.csv
│   ├── airline_route_performance.csv
│   ├── airport_lookup.csv
│   ├── airline_monthly_2021_2026.csv
│   ├── airline_ontime_forecast_2026_2027.csv
│   ├── seasonal_weather_pattern_2021_2025.csv
│   ├── airline_daily_2021_2026.csv
│   ├── monthly_ontime_rate.csv
│   ├── delay_causes.csv
│   └── top_delayed_routes.csv
│
└── images/
    ├── README.md
    └── weather_delay_vs_ontime.png
```

---

## 🚀 Explore the Project

### 📓 Python Analysis

[View the Jupyter Notebook](notebooks/airline_final_project.ipynb)

Explore the Python-based data preparation, exploratory analysis, and forecasting workflow.

### 📊 Processed Datasets

[Explore the Data Folder](data/)

Review the selected analytical datasets used throughout the project.

### 🖼️ Project Visualizations

[Explore the Images Folder](images/)

View charts supporting the analysis and its findings.

---

## 💡 Business Value

This analysis demonstrates how historical transportation data can support operational decision-making.

Potential applications include:

- Identifying patterns associated with unreliable flight operations.
- Comparing airline and airport performance.
- Monitoring weather-related disruptions.
- Supporting route-level performance assessment.
- Understanding seasonal variations.
- Providing a forecasting perspective for future planning.

The project illustrates a complete analytical workflow, from raw data acquisition to business-oriented reporting.

---

## 👩‍💻 About the Author

**Zahra Ghaedian**

Data Analytics & AI | Python | SQL | Tableau | Power BI | Data Visualization

Interested in transforming complex datasets into meaningful insights and developing data-driven solutions for real-world business challenges.

🔗 **GitHub:** https://github.com/zahraaghaedianroonizi

---

### ⭐ Thank you for exploring this project!

*Turning millions of flight records into meaningful insights — one analysis at a time.* ✈️📊
