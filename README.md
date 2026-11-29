# Telco-Customer-Churn-Analytics
## Project Overview
This project presents an interactive three-page **Telco Customer Churn & Retention Analytics** dashboard built in **Power BI**. The workflow begins with a raw telecommunications dataset sourced from **Kaggle**, imported into **phpMyAdmin (MySQL)** for database storage, extracted and cleaned in **R**, exported as a cleaned dataset (`Telco_Churn_Cleaned`), and finally modeled and visualized in Power BI to uncover churn drivers and quantify revenue at risk.

## End-to-End Data Pipeline
1. **Data Sourcing (Kaggle):** Obtained the raw Telco Customer Churn dataset from Kaggle.
2. **Database Storage (phpMyAdmin):** Imported and managed the raw dataset in MySQL via phpMyAdmin.
3. **Data Cleaning & Export (R):** Loaded the data into R, performed data cleaning and preprocessing steps, and exported the processed dataset (`Telco_Churn_Cleaned`) for downstream analysis.
4. **Analytics & Visualization (Power BI):** Built DAX measures (`CustomerCount`, `ChurnedCustomers`, `Churn_Rate`, `Avg_monthly_Charges`, `Revenue_Risk`) and designed three interactive pages (**Overview**, **Churn Drivers**, and **Revenue Risk**) with synced slicers and dynamic tenure animation.

## DAX Measures

| Measure | DAX Formula | Description |
| :--- | :--- | :--- |
| **CustomerCount** | `CustomerCount = COUNT(Telco_Churn_Cleaned[customerID])` | Total number of customers in the dataset. |
| **ChurnedCustomers** | `ChurnedCustomers = CALCULATE(COUNT(Telco_Churn_Cleaned[customerID]), Telco_Churn_Cleaned[Churn] = "Yes")` | Total count of customers who churned. |
| **Churn_Rate** | `Churn_Rate = DIVIDE([ChurnedCustomers], [CustomerCount], 0)` | Percentage/ratio of churned customers out of total customers. |
| **Avg_monthly_Charges** | `Avg_monthly_Charges = AVERAGE(Telco_Churn_Cleaned[MonthlyCharges])` | Average monthly charge across selected customers. |
| **Revenue_Risk** | `Revenue_Risk = CALCULATE(SUM(Telco_Churn_Cleaned[TotalCharges]), Telco_Churn_Cleaned[Churn] = "Yes")` | Total historical charges associated with churned customers (revenue at risk). |
