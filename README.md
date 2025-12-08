# Retail Sustainability Analysis
Quantifying retail sustainability with synthetic data, exploratory analysis, and an interactive Power BI dashboard.

This project analyzes retail sales and sustainability performance across multiple product categories. It combines synthetic data generation in Python, Exploratory Data Analysis (EDA), feature engineering, and a Power BI dashboard to evaluate:
- Revenue
- Emissions (per unit and total)
- Waste
- Product returns
  
The goal is to demonstrate how data science can support sustainability-focused decision making—a growing priority in modern retail and other businesses.

## Project Overview
This repository contains an end‑to‑end analytics workflow:
- Synthetic dataset generation of retail transactions
- Sustainability metrics engineered at product/category level:
    - Emissions per unit
    - Total emissions
    - Waste units
    - Return probability
    - Sustainability index
- Exploratory Data Analysis (EDA) in Jupyter Notebooks
- Power BI dashboard with category-wise insights and KPIs
- Actionable insights useful for sustainability reporting and decision making

## Repository Structure

 * [data](data)
   * [synthetic_retail_sustainability_advanced.csv](data/synthetic_retail_sustainability_advanced.csv)
   * [cleaned_retail_sustainability.csv](data/cleaned_retail_sustainability.csv)
 * [notebooks](notebooks)
   * [EDA_Retail_Sustainability.ipynb](notebooks/EDA_Retail_Sustainability.ipynb)
   * [Feature_Engineering_Retail.ipynb](notebooks/Feature_Engineering_Retail.ipynb)
   * [Project_Documentation.ipynb](notebooks/Project_Documentation.ipynb)
 * [powerbi](powerbi)
     * [powerbi/Category-wise-dashboards](powerbi/Category-wise-dashboards)
        * [Category_Beauty.jpg](Category-wise-dashboard/Category_Beauty.jpg)
        * [Category_Clothing.jpg](Category-wise-dashboard/Category_Clothing.jpg)
        * [Category_Electronics.jpg](Category-wise-dashboard/Category_Electronics.jpg)
        * [Category_Home.jpg](Category-wise-dashboard/Category_Home.jpg)
        * [Category_Sports.jpg](Category-wise-dashboard/Category_Sports.jpg)
    * [Retail_Sustainability_Dashboard.pbix](powerbi/Retail_Sustainability_Dashboard.pbix)
 * [src](src)
   * [generate_synthetic_data.ipynb](src/generate_synthetic_data.ipynb)
 * [README.md](README.md)

## Key Features
### **1. Synthetic Data Generation (Python)**
Located in: src/generate_synthetic_data.py

The project uses Python to create a **realistic synthetic retail dataset** with embedded sustainability behavior and business logic.

**Key aspects:**

- Category-specific:
    - Pricing
    - Sales volumes
    - Waste rates
    - Return rates
    - Emission factors
- Generation of core **sustainability metrics**, including:
    - Total emissions
    - Emission per unit
    - Sustainability index
    - Waste contribution
    - Return probability
    - Revenue impact of sustainability performance
      
This makes the dataset suitable for experimentation, analytics practice, and dashboard-building without needing access to confidential real-world retail data.

### **2. Exploratory Data Analysis (EDA) & Feature Engineering**
Located in:
- notebooks/EDA_Retail_Sustainability.ipynb
- notebooks/Feature_Engineering_Retail.ipynb
  
The analysis focuses on understanding both **commercial performance** and **environmental impact**.

**Core EDA steps:**
- Distribution analysis of:
    - Revenue
    - Waste
    - Returns
    - Emissions
- Category-wise performance comparison
- Correlation analysis across:
    - Financial metrics (revenue, returns)
    - Sustainability metrics (emissions, waste, sustainability index)

**Feature engineering:**

- Construction of an interpretable Sustainability Index combining:
    - Emissions intensity
    - Waste contribution
    - Return behavior
- Derived KPIs that can be directly consumed by Power BI:
    - Emissions per unit
    - Waste units per category
    - Return rate
    - Revenue vs. sustainability trade-offs
  
### **3. Power BI Dashboard**
- Located in: powerbi/Retail_Sustainability_Dashboard.pbix
- Preview images in: powerbi/Category-wise-dashboards/

The Power BI dashboard transforms the analytical work into a **business-friendly interface**.

**Dashboard components:**
- **Category-wise KPI cards:**
    - Total Revenue
    - Total Emissions
    - Total Waste
    - Return Rate
    - Sustainability Index
- **Interactive slicers:**
    - Category
    - Product
- **Visuals:**
    - Scatter plots for revenue vs. emissions
    - Bar charts for category contributions
    - Category comparison views (Beauty, Clothing, Electronics, Home, Sports)

**Purpose:**
- Quickly identify **high-impact categories** for sustainability improvements.
- Support **reporting**and **stakeholder communication** with clear, visual metrics.

## Key Insights from the Dashboard
From the analysis and dashboard views, several category-level patterns emerge:

- **Electronics**
   - Highest revenue
   - Also high emissions
   - Represents a prime area for focusing **low-carbon supply chain** and **product design** initiatives.
     
- **Beauty**
   - Lowest revenue
   - Nearly zero waste and very low returns
   - Demonstrates how **operational discipline** and efficient processes can lead to a strong sustainability profile.
     
- **Home**
    - Most balanced performance across revenue, emissions, waste, and returns
    - Can serve as a **benchmark** for what sustainable growth looks like.

- **Sports**
    - High sales volume
    - Among the highest emissions
    - Suggests opportunities in **materials**, **logistics optimization**, and **product lifecycle** programs.

- **Clothing**
    - Moderate revenue
    - Moderate emissions and waste
    - A pragmatic starting point for **incremental sustainability improvements** with manageable revenue risk.

## **Conclusion**
This project demonstrates how data science and BI tools can work together to:

- Quantify retail sustainability using structured metrics.
- Reveal trade-offs between commercial success and environmental impact.
- Provide a foundation for sustainability-aligned decision making.

By integrating:

- Python (for data generation, EDA, feature engineering), and
- Power BI (for interactive visualizations and business-facing dashboards),
the workflow is both analytically rigorous and accessible to non-technical stakeholders.

## **Technical Skills Demonstrated**
- **Programming & Data Handling**

    - Python (Pandas, NumPy)
    - Data cleaning and preprocessing
    - Synthetic data generation for analytics use cases
    - Feature engineering for custom KPIs (e.g., Sustainability Index)

- **Analysis & Visualization**

    - Exploratory Data Analysis (EDA) in Jupyter Notebook
    - Statistical summaries and trend analysis
    - Visualizations using Matplotlib and Seaborn (distributions, correlations, category comparisons)

- **Business Intelligence & Dashboards**

    - Power BI Desktop
    - Building interactive dashboards with:
        - KPI cards
        - Bar charts, scatter plots
        - Slicers (category, product)
    - Designing metrics and visuals for non-technical stakeholders

## **Future Work**
This framework can be extended in several directions:

- **Forecasting:**
    - Demand forecasting with associated emissions projections.
- **Customer segmentation:**
    - Group customers based on sustainability-related behavior (e.g., return patterns, eco-friendly product choices).
- **Scenario modeling:**
    - Simulate effects of:
      - Low-carbon product lines
      - Waste reduction initiatives
      - Return policy changes
- **Real-world integration:**
    - Replace or augment synthetic data with real retail datasets.




