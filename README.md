# Car Sales Data Analysis Project

## Overview
This project analyzes car sales data to find patterns in pricing, manufacturers, fuel types, and the effect of car attributes like mileage and engine size on prices. The main goal is to practice data cleaning, exploration, and visualization in Python.

## Dataset
The dataset used is car_sales.csv, which contains around 5000 rows and the following columns:
- Manufacturer (Ford, BMW, Toyota, VW, Porsche, etc)
- Model (Focus, RAV4, Polo, 718 Cayman, etc)
- Engine size (1.4, 1.6, 1.8, etc)
- Fuel type (Petrol, Diesel, Hybrid)
- Year of manufacture (from 1990 onwards)
- Mileage (example: 57,850 km, 127,300 km)
- Price ($) (example: 3,074, 24,072, 49,704)

## Features of the Analysis
1. Data Cleaning and Preparation  
   - Removed missing values  
   - Converted string numbers into numeric values  
   - Standardized column names  

2. Exploratory Data Analysis  
   - Summary statistics for all attributes  
   - Average car price by manufacturer  
   - Average mileage grouped by fuel type  

3. Data Visualization  
   - Price vs Year: how car values change with manufacturing year  
   - Manufacturer comparison: which brands are most expensive on average  
   - Mileage distribution: how mileage is spread across the dataset  
   - Mileage vs Price: relationship between mileage and price, grouped by fuel type  

## Requirements
To run this project you need:
- Python 3.x
- pandas
- matplotlib
- seaborn

(Install with: pip install pandas matplotlib seaborn)

## Usage
1. Place the car_sales.csv file in the same folder as the script.  
2. Run the script in Jupyter Notebook or any Python IDE.  
3. The program will print statistics and generate graphs automatically.  

## Visual Outputs
The script generates four main plots:
- Line chart showing average prices over the years  
- Bar chart comparing average prices by manufacturer  
- Histogram showing the distribution of car mileage  
- Scatter plot showing the relationship between mileage and price, grouped by fuel type  

## Notes
- The script cleans the dataset before analysis  
- Numeric conversions are handled with error coercion to avoid crashes  
- If the dataset has different column names, the code normalizes them automatically  