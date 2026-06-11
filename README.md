# Enterprise Data Reconciliation Project

## Overview
This project simulates a real-world enterprise data reconciliation process involving customer records, transaction logs, and exchange rate data.

## Project Objectives
- Extract active customer records using SQL Window Functions
- Parse unstructured transaction logs using Regex
- Reconcile financial data using exchange rates
- Convert EUR transactions to USD
- Build business intelligence dashboards

## Technologies Used
- Python
- Pandas
- SQL
- SQLite
- Regular Expressions (Regex)
- Matplotlib

## Project Workflow

### Phase 1: SQL Extraction
Used ROW_NUMBER() Window Function to identify the latest active customer records.

Result:
- Active Users: 14,183

### Phase 2: Log Parsing
Extracted:
- Date
- User ID
- Product ID
- Euro Value

Result:
- Transactions Extracted: 94,902

### Phase 3: Financial Reconciliation
- Merged exchange rate data
- Applied forward-fill for missing weekend rates
- Converted EUR to USD
- Joined active customers

Result:
- Final Reconciled Records: 53,899

### Phase 4: Dashboard Development
Generated:
- Monthly Revenue Trend
- Top 5 Valuable Customers

## Final Results

| Metric | Value |
|----------|----------|
| Active Users | 14,183 |
| Transactions Extracted | 94,902 |
| Final Records | 53,899 |

## Key Skills Demonstrated
- SQL Window Functions
- Data Cleaning
- Data Wrangling
- Regex
- Time-Series Reconciliation
- Data Visualization

## Author
Veda Vedya Ram Mundru
