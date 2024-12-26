# Executive Summary 

Exploratory Data Analysis of New York City TLC Data

Executive summary report

Commission Prepared by Automatidata

## Project Overview

The NYC Taxi & Limousine Commission has contracted with Automatidata to build a regression model that predicts taxi cab ride fares. In this part of the project, the data needs to be analyzed, explored, cleaned and structured prior to any modeling.

## Key Insights 

### The Problem: 

After running initial exploratory data analysis (EDA) on a sample of the data provided by New York City TLC, it is clear that some of the data will prove an obstacle for accurate ride fare prediction. Namely, trips that have a total cost entered, but a total distance of “0.” At this point, our analysis indicates these to be anomalies or outliers that need to be factored into the algorithm or removed completely.

### Proposed solution: 

After analysis, we recommend removing outliers with a total distanced recorded of 0. 

### Keys to success

Ensuring with New York City TLC that the sample provided is an accurate reflection of their data as a whole.

Plan for handling other outliers, such as low trip distance paired with high costs.

## Details 

As a result of the conducted exploratory data analysis, the Automatidata data team considered trip distance and total amount as key variables to depict a taxi cab ride. The provided scatter plot shows the relationship between the two variables. This scatter plot was created in Tableau to enhance the provided visualization.

[Graph displaying New York City TLC data plotting variables for total distance and total amount.](https://public.tableau.com/views/TLCtotaldistanceandtotalamountin2017/Sheet1?:language=en-GB&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

Alt Text: Graph displaying New York City TLC data plotting variables for total distance and total amount.

## Next Steps 

Determine any unusual data points that could pose a problem for future analysis in predicting trip fares.

For example, locations that have longer durations.

Determine the variables that have the largest impact on trip fares.

Filter down to consider the most relevant variables for running regression, statistical analysis, and parameter tuning.

# Tableau visualization

[Tableau visualization](https://public.tableau.com/app/profile/grow.with.google/viz/TLCtotaldistanceandtotalamountin2017/Sheet1)

# Data Dictionary 

This project uses a dataset called 2017_Yellow_Taxi_Trip_Data.csv. It data gathered by the New York City Taxi & Limousine Commission and published by the city of New York as part of their NYC Open Data program. In order to improve the learning experience and shorten runtimes, a sample was drawn from the 113 million rows in the 2017 Yellow Taxi Trip Data table.

The dataset contains:

408,294 rows – each row represents a different trip

18 columns

Refer to [NYC Open Data](https://data.cityofnewyork.us/Transportation/2017-Yellow-Taxi-Trip-Data/biws-g3hs) for more information related to this dataset.
