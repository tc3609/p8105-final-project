311 complaints and rodent inspections
================
Sameera
2026-12-04

# Introduction

This analysis examines the extent to which 311 rodent-related complaints
correspond to inspection-confirmed rodent activity across Manhattan
between 2014 and 2024.

# Data Import and Cleaning

## Step 1 — Historical 311 Complaints (2014–2019)

### Download historical data

### Import historical data

## Step 2 — Recent 311 Complaints (2020–2024)

### Download recent data

### Import recent data

## Step 3 — Inspect the raw datasets

### Check date ranges

### Compare column names

## Step 4 — Cleaning and Combining 311 Complaints

### Define the cleaning function

### Apply the cleaning function

### Combine both datasets

### Inspect the combined dataset

## Step 5 — Data Quality Assessment

### Check duplicate complaint IDs

### Check annual coverage

### Verify the combined date range

### Examine ZIP codes

### Assess missing values

### Verify download completeness

The following API checks were run manually and matched the downloaded
counts (43,122 historical and 49,409 recent records). They are not rerun
during knitting.

### Summary of data quality and cleaning decisions

The initial combined 311 dataset contained 92,531 unique rodent-related
complaints recorded in Manhattan between January 1, 2014, and December
31, 2024. No duplicate complaint identifiers or missing dates were
identified. In the initial import, missing values were primarily
observed in BBL (17.2%), geographic coordinates (0.99%), and ZIP codes
(0.10%). Records with missing geographic information are retained for
temporal analyses and will be excluded from specific geographic analyses
where the corresponding information is required. All complaint
descriptors are retained for now. Unusual ZIP codes will be investigated
before geographic analysis. These decisions are provisional pending
group discussion.
