# Varanta Market - Delivery Performance Analytics

## Project Overview

This is an end-to-end Power BI project focused on
e-commerce delivery performance in Brazil.

The goal of this project is to understand why orders
are delivered late, identify which state needs the most
improvement, and provide a business recommendation.

## Business Questions

- Which states have the highest late delivery rates?
- How does late delivery affect customer reviews?
- Are delivery delays mainly caused by sellers or carriers?
- Which state should be selected for a six-week delivery pilot?

## Tools and Technologies

- Power BI Desktop
- Power Query (M)
- DAX
- Data Modeling
- CSV Files

## What I Did

### 1. Data Cleaning and Validation

- Imported data from multiple CSV files.
- Created reusable Power Query functions.
- Checked missing values and data quality issues.
- Validated order counts and delivery status.

### 2. Data Modeling

- Built a star schema with fact and dimension tables.
- Created a date table for time-based analysis.
- Defined one-to-many relationships between tables.

### 3. DAX Calculations

Created measures for:

- Total Orders
- Delivered Orders
- Eligible Orders
- Late Orders
- Late Delivery Rate
- Gross Merchandise Value (GMV)
- Month-over-Month and Year-over-Year Growth
- Seller and Carrier Delays

### 4. Dashboard Development

Created three interactive report pages:

- **Overview:** Overall delivery performance and trends.
- **Where:** Delivery performance by state.
- **Buyers:** Customer reviews and delivery performance.

## Key Findings

| Metric | Result |
|---|---:|
| Total Order Records | 40,000 |
| Late Orders | 2,931 |
| Excluded Orders | 1,302 |
| Eligible Orders in Bahia | 3,356 |
| Late Delivery Rate in Bahia | 18.74% |

## Business Recommendation

Based on the analysis, I recommend selecting Bahia (BA)
for a six-week delivery improvement pilot, with a focus
on carrier-related delays.

## Conclusion

Through this project, I practiced the complete Power BI
workflow, including data cleaning, data validation,
data modeling, DAX calculations, report development,
and business analysis.

## Author

Yushan (Susan) Mu
