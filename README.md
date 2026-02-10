📊 Sales & Operations Intelligence Dashboard
📌 Project Overview

This project presents an end-to-end Business Intelligence solution built in Power BI, focused on analyzing sales performance, customer behavior, product profitability, and sales representative effectiveness.

The dashboard simulates a company providing technology and consulting services, aiming to transform raw operational data into actionable insights for management and decision-making.

🎯 Business Objectives

The dashboard was designed to help stakeholders:

Monitor total sales and order volume

Track sales trends over time

Evaluate sales representative performance

Understand customer and industry contributions

Analyze product performance and discount impact

The goal is to support both strategic decision-making and operational optimization.

🗂 Data Sources

The report integrates multiple structured datasets:

1️⃣ Sales (Fact Table)

Contains transactional sales data:

Sale date

Customer

Product

Sales representative

Quantity sold

Discount applied

2️⃣ Customers (Dimension)

Industry

Country

Customer name

3️⃣ Products (Dimension)

Product name

Category (Services, Software, Support)

Unit price

4️⃣ Sales Representatives (Dimension)

Region

Seniority

🧠 Data Modeling

A star schema was implemented:

Fact Table	Dimension Tables
Sales	Customers
	Products
	SalesReps
	DateTable

Key modeling steps:

Creation of a dedicated Date table for time intelligence

Data type corrections and cleansing in Power Query

Relationship design to ensure accurate aggregations

🧮 Key DAX Measures

The following business KPIs were implemented:

Total Sales – revenue after discounts

Total Orders – number of transactions

Average Order Value

Total Quantity Sold

Average Discount

These measures transform raw data into meaningful business indicators.

📊 Dashboard Structure
🟦 Executive Sales Overview

High-level KPIs and trends:

Total Sales

Total Orders

Average Order Value

Total Quantity Sold

Sales by Category

Sales Trend Over Time

Interactive filters by Country, Category, and Sales Rep

🟩 Sales Rep Performance

Sales team analysis:

Revenue by sales representative

Order volume per rep

Regional performance comparison

🟧 Customer Insights

Customer-focused analysis:

Sales by customer

Sales by industry

Sales by country

🟪 Product Performance

Product-level business analysis:

Revenue by product

Quantity sold per product

Average discount per product to evaluate pricing strategy

⚙️ BI Capabilities Demonstrated

This project highlights practical Business Intelligence skills:

✔ Data cleaning and transformation in Power Query
✔ Star schema data modeling
✔ Creation of business-driven DAX measures
✔ Interactive report design
✔ KPI-focused executive dashboards
✔ Analytical breakdown by customer, product, and sales team

🚀 Tools Used

Power BI Desktop

DAX (Data Analysis Expressions)

Power Query (ETL)

👨‍💼 Author

Vasil Radnev
Junior Business Intelligence / Business Analyst

📍 Sofia, Bulgaria
🔗 GitHub: github.com/vradnev19

📢 Notes

This is a portfolio project created to demonstrate Business Intelligence, data modeling, and reporting capabilities in a realistic business scenario.
