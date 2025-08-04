# README: Data Cleaning and Preprocessing

## Overview

This project involves cleaning and preprocessing a raw sales dataset (`sales_data_sample.csv`) to prepare it for analysis. The original dataset contained null values, duplicate rows, inconsistent text formats, and non-uniform date formats.

## Cleaning Steps

- **Encoding fixed:** Loaded dataset using `latin1` encoding to avoid Unicode errors.
- **Duplicates removed:** Dropped all duplicate rows.
- **Missing values handled:** Removed or filled rows with critical missing values.
- **Text standardized:**  
  - Cleaned and title-cased `country` names.  
  - Standardized `status` and `dealsize` fields to uppercase.
- **Date formats unified:** Converted `orderdate` column to datetime format with the pattern `%m/%d/%Y %H:%M`.
- **Column headers cleaned:** Converted all column names to lowercase and replaced spaces with underscores.
- **Data types fixed:** Converted numeric columns such as `quantityordered`, `priceeach`, and `sales` to appropriate numeric types.

## Deliverables

- `cleaned_sales_data.csv`: The cleaned and preprocessed dataset ready for further analysis.

## Usage

Load the cleaned CSV file into your preferred analysis tool (Python, Excel, etc.) for further processing or modeling.

---

*This README provides a summary of the cleaning steps applied to ensure data quality and consistency.*
