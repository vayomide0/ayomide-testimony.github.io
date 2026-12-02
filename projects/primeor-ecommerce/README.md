# E-Commerce Sales Performance Analysis

**Organisation:** Primeor Solutions  
**Project Type:** Data Analytics Internship Project  
**Role:** Data Analyst Intern  
**Tools:** Microsoft Excel, SQL and Power BI

## 1. Introduction

The increasing availability of transactional data has created opportunities for businesses to better understand their sales performance, customer purchasing patterns, product profitability and operational activities.

However, raw data alone does not provide meaningful business information. It must be properly cleaned, analysed and presented before it can support effective decision-making.

This project focuses on analysing an e-commerce dataset to evaluate business performance across different markets, regions, product categories, customer segments and shipping methods.

The project applies Microsoft Excel, Structured Query Language (SQL) and Microsoft Power BI to transform raw transactional records into meaningful analytical findings and business recommendations.

The analysis covers data preparation, exploratory analysis, business performance evaluation, SQL querying and interactive dashboard development.

## 2. Background of the Study

The project was undertaken as part of a Data Analytics Internship with Primeor Solutions.

The assignment involved working with an e-commerce transactional dataset containing information relating to orders, customers, products, sales, profits, discounts, regions, markets and shipping methods.

The dataset provided an opportunity to examine different aspects of business performance, including:

- Sales and profit distribution across regions and markets.
- Performance of different product categories and subcategories.
- Customer purchasing performance.
- The relationship between discounts and profitability.
- Monthly sales performance.
- Shipping method usage.
- Orders and products generating negative profit.

By examining these areas, the project aimed to identify patterns, highlight areas of strong performance and reveal areas that may require management attention.

## 3. Problem Statement

E-commerce businesses generate large volumes of transactional data through their daily operations. Without proper analysis, it may be difficult to identify the factors influencing revenue, profitability, customer performance and operational efficiency.

The dataset used in this project required systematic cleaning and analysis to make it suitable for business reporting.

The major analytical challenges addressed in this project included:

1. Preparing raw transactional data by identifying duplicates, missing values and inconsistencies.
2. Understanding sales and profit performance across different regions, markets and product categories.
3. Identifying the products and customers contributing significantly to business performance.
4. Examining discount patterns and identifying orders with negative profit.
5. Evaluating monthly sales trends and shipping method usage.
6. Presenting the results in a clear and interactive dashboard.

The project therefore used data analytics techniques to convert the available transactional data into useful information that could support business understanding and decision-making.

## Project Workflow

```mermaid
flowchart TD
    A["Raw E-Commerce Dataset"] --> B["Data Cleaning and Preparation"]
    B --> C["Exploratory Data Analysis"]
    C --> D["SQL Business Analysis"]
    D --> E["Power BI Dashboard Development"]
    E --> F["Business Insights"]
    F --> G["Recommendations"]
```
## 4. Project Aim and Objectives

### 4.1 Project Aim

The aim of this project was to analyse an e-commerce sales dataset using Microsoft Excel, SQL, and Power BI to evaluate business performance, identify sales and profit trends, and generate actionable insights that could support better business decisions.

### 4.2 Project Objectives

The specific objectives were to:

1. Clean and prepare the raw dataset by identifying duplicates, missing values, inconsistent text entries, and incorrect data formats.
2. Perform exploratory data analysis using Microsoft Excel to understand sales, profit, discounts, and order performance.
3. Use SQL queries to investigate business performance across markets, regions, product categories, customers, and shipping methods.
4. Develop an interactive Power BI dashboard to present key performance indicators and business trends.
5. Identify profitable products, underperforming areas, and potential business improvement opportunities.
6. Provide data-driven recommendations to support sales growth and profitability.

## 5. Dataset Description

The project used an e-commerce sales dataset containing information about customer orders, products, sales transactions, discounts, profits, shipping methods, and geographical markets.

The original dataset contained **51,325 records**. Following data cleaning, **51,257 records** were retained for analysis.

The dataset provided the information needed to examine sales performance, profitability, customer purchasing patterns, product performance, and market contribution.

## 6. Tools and Technologies

The following tools were used throughout the project:

### Microsoft Excel
Used for data cleaning, data preparation, exploratory analysis, calculations, and pivot table analysis.

### SQL
Used to query the cleaned dataset, aggregate business information, rank products and customers, and identify important business trends.

### Microsoft Power BI
Used to develop interactive dashboards and visualise key performance indicators, sales trends, product performance, and customer insights.

## 7. Data Cleaning and Preparation

Data cleaning was performed using Microsoft Excel to improve the quality, consistency, and reliability of the dataset before analysis.

The following operations were carried out:

1. **Duplicate Removal:** Identified and removed 54 duplicate records from the original dataset.
2. **Missing Values:** Identified records with missing values. A total of 14 records with missing profit values were removed.
3. **Unknown Customer Names:** Missing customer names were retained and represented as "Unknown" rather than deleting those records.
4. **Text Standardisation:** Reviewed inconsistent text entries and standardised values where necessary.
5. **Date and Numerical Validation:** Checked date formats and numerical fields to ensure they were suitable for analysis.
6. **Formatting:** Removed unnecessary spaces and corrected formatting inconsistencies.

### Data Cleaning Summary

| Description | Number of Records |
|---|---:|
| Original dataset | 51,325 |
| Duplicate records removed | 54 |
| Records with missing profit removed | 14 |
| Final cleaned dataset | 51,257 |

The cleaned dataset was then used for exploratory analysis, SQL querying, and Power BI dashboard development.

## 8. Exploratory Data Analysis (Excel)

After cleaning the dataset, Microsoft Excel was used to explore the data and understand the overall business performance.

The analysis focused on key performance indicators (KPIs), sales distribution, profitability, product performance, and regional trends.

### 8.1 Key Performance Indicators (KPIs)

The following KPIs were calculated from the cleaned dataset:

| Key Performance Indicator | Result |
|---|---:|
| Total Sales | $12,632,373 |
| Total Profit | $1,467,497.61 |
| Average Discount | 14.29% |
| Total Orders | 25,026 |

### 8.2 Excel Analysis Performed

The following analyses were carried out:

- Calculated total sales and total profit to measure overall business performance.
- Calculated the average discount to understand the level of discounts offered.
- Identified the top five products by sales and products generating losses.
- Compared sales performance across different regions.
- Examined profit contribution across product categories.
- Used Pivot Tables and Pivot Charts to summarise and visualise business performance.
- Analysed monthly sales trends to identify changes in sales over time.

### 8.3 Excel Findings

The analysis provided an overview of the company's sales and profitability. It also helped identify differences in regional performance, category contributions, and monthly sales patterns.

These findings provided a foundation for the more detailed SQL analysis and Power BI dashboard development.

## 9. SQL Analysis and Business Insights

SQL was used to investigate the cleaned e-commerce dataset and answer business questions relating to market performance, product profitability, customer activity, discounts, shipping methods, and sales trends.

The analysis involved filtering, grouping, aggregating, and sorting records to identify important business patterns.

### 9.1 Market Performance

The market revenue analysis showed the following results:

| Market | Revenue (USD) |
|---|---:|
| APAC | $3,581,361 |
| EU | $2,936,867 |
| US | $2,295,756 |
| LATAM | $2,163,876 |
| EMEA | $804,920 |
| Africa | $783,261 |
| Canada | $66,332 |

**Key Insight:** APAC recorded the highest revenue, while Canada recorded the lowest revenue among the markets analysed.

                  ** MARKET REVENUE CHART.

![Revenue by Market](market_revenue.png)


### 9.2 Profitability by Product Category

The analysis compared the total profit generated by the three major product categories.

| Category | Total Profit (USD) |
|---|---:|
| Technology | $663,200.67 |
| Office Supplies | $518,171.50 |
| Furniture | $286,124.72 |

**Key Insight:** Technology generated the highest profit, while Furniture recorded the lowest profit contribution.


                 ** PROFIT CATEGORY CHART.
![Profit by Category](profit_by_category.png)

### 9.3 Shipping Mode Analysis

The shipping analysis examined the frequency of shipping methods and their associated sales.

| Shipping Mode | Reported Count | Sales (USD) |
|---|---:|---:|
| Standard Class | 30,756 | $7,572,586 |
| Second Class | 10,301 | $2,562,465 |
| First Class | 7,503 | $1,830,573 |
| Same Day | 2,697 | $666,749 |
**Key Insight:** Standard Class was the most frequently recorded shipping method and accounted for the highest reported sales.

                  ** SALES BY SHIPPING CHART.
![Sales by Shipping Mode](sales_by_shipping_mode.png)

### 9.4 Top Performing Products

The product profitability analysis identified products generating the highest profit.

| Product | Profit (USD) |
|---|---:|
| Canon Imageclass 2200 Advanced Copier | $25,199.94 |
| Cisco Smart Phone, Full Size | $17,238.52 |
| Motorola Smart Phone, Full Size | $17,027.14 |

**Key Insight:** The Canon Imageclass 2200 Advanced Copier recorded the highest reported profit among the products highlighted.

### 9.5 Discount Analysis

The category discount analysis showed that Office Supplies had the highest average discount, at approximately 12%.

**Key Insight:** Discount levels should be monitored to ensure promotional pricing supports sales without unnecessarily reducing profitability.

### 9.6 Loss-Making Orders

SQL was also used to identify orders and products associated with negative profit.

One of the major findings was:

- **Order ID:** CA-2013-108196
- **Product:** Cubify Cubex 3D Printer Double Head Print
- **Reported Loss:** -$6,599.98

**Key Insight:** Identifying loss-making transactions can help the business investigate pricing, discounting, and product costs.

### 9.7 Monthly Sales Trend

The monthly sales analysis examined changes in sales performance over time.

**Key Insight:** Sales generally increased toward the end of the year, with stronger performance during the fourth quarter, particularly November and December.

### 9.8 Summary of SQL Findings

The SQL analysis identified APAC as the leading revenue market, Technology as the most profitable product category, Standard Class as the most frequently recorded shipping method, and Office Supplies as the category with the highest average discount.

These findings provided useful information for evaluating business performance and developing recommendations for improved profitability and sales management.

## 10. Power BI Dashboard Development

Microsoft Power BI was used to transform the analysed dataset into an interactive dashboard. The dashboard was designed to provide a visual overview of business performance and make important trends easier to understand.

The dashboard was organised into three main pages:

### 10.1 Executive Overview

This page provides a summary of the business's overall performance through key performance indicators, including:

- Total Sales
- Total Profit
- Total Orders
- Average Discount
### Dashboard Screenshots

#### 1. Executive Overview
![Executive Overview](power-bi/executive-overview.png)


### 10.2 Sales Analysis

This page focuses on sales performance across different business dimensions, including:

- Sales by region and market
- Monthly sales trends
- Sales by product category
- Sales performance comparisons

#### 2. Sales Analysis
![Sales Analysis](power-bi/sales-analysis.png)

### 10.3 Product and Customer Insights

This page provides further analysis of product and customer performance, including:

- Product profitability
- Customer performance
- Profit by sub-category
- Sales and profit by customer segment

  #### 3. Product & Customer Insights
![Product and Customer Insights](power-bi/product-customer-insights.png)

The interactive dashboard allows users to explore the results and identify patterns that can support business decisions.

## 11. Business Recommendations

Based on the findings from the Excel, SQL, and Power BI analyses, the following recommendations are proposed:

1. **Strengthen Market Performance:** Maintain strong performance in APAC while investigating opportunities to improve revenue in lower-performing markets, particularly Canada and Africa.

2. **Improve Furniture Profitability:** Review Furniture pricing, sourcing costs, and discount practices to identify opportunities to improve its relatively low profit contribution.

3. **Monitor Discount Strategies:** Evaluate discount policies, especially in Office Supplies, to ensure promotions contribute positively to business performance.

4. **Investigate Loss-Making Products:** Review products and orders generating negative profit to identify possible pricing, cost, or discount-related issues.

5. **Review Shipping Performance:** Maintain the reliability of Standard Class shipping while monitoring delivery performance and shipping costs.

6. **Improve Customer and Product Strategies:** Use customer and product performance insights to support customer retention, cross-selling, and inventory planning.

7. **Prepare for Seasonal Demand:** Plan inventory and promotional activities ahead of the stronger fourth-quarter sales period, particularly November and December.

## 12. Conclusion

This project demonstrated how data analytics tools can be used to transform raw e-commerce data into meaningful business insights.

Using Microsoft Excel, SQL, and Power BI, the project covered data cleaning, exploratory data analysis, business querying, data visualisation, and the interpretation of business performance.

The analysis revealed important patterns in market revenue, product profitability, discount strategies, shipping methods, customer activity, and monthly sales trends.

The project also highlighted areas requiring business attention, including improving Furniture profitability, monitoring discount practices, investigating loss-making transactions, and strengthening performance in lower-revenue markets.

Overall, the project strengthened my practical skills in data cleaning, Excel analysis, SQL querying, dashboard development, and communicating data-driven findings.
It also demonstrated the importance of using data to support informed business decisions.



## Key Project Outcomes

- Cleaned and prepared 51,257 e-commerce records.
- Analysed sales and profitability using Excel.
- Used SQL to investigate business performance and identify key insights.
- Developed a three-page Power BI dashboard.
- Provided recommendations to support business decision-making.


## Project Files and Resources

- [Excel Analysis](excel/)
- [SQL Queries](<PRIMEOR%20SQL.sql>)
- [Power BI Dashboard](power-bi/)
- [Dashboard Screenshots](power-bi/)

  
---

© 2026 Adeyemi Ayomide Testimony. All Rights Reserved.
