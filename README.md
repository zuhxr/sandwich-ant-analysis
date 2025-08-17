# Sandwich Ant Analysis

A comprehensive statistical analysis project investigating which factors influence ant attraction to sandwiches.

## 📊 Project Overview

This project analyzes experimental data to determine how different sandwich components (bread type, toppings, and butter) affect ant attraction. The analysis includes descriptive statistics, visualizations, ANOVA testing, and post-hoc analyses.

## 🎯 Research Question

**Which sandwich factors most significantly influence ant attraction?**

## 📁 Project Structure

```
Statistical report/
├── main.ipynb          # Main analysis notebook
├── sandwich.csv        # Experimental data
└── README.md          # Project documentation
```

## 📈 Key Findings

### Statistical Significance
- **Topping** has the strongest effect (p < 0.001, η² = 0.345)
- **Butter** has a moderate effect (p = 0.003, η² = 0.129)
- **Bread type** has minimal effect (p > 0.05, η² = 0.004)

### Ant Attraction Rankings

**By Topping:**
1. Ham and gherkins: 55.50 ants (highest)
2. Peanut butter: 40.38 ants
3. Yeast spread: 34.62 ants (lowest)

**By Butter:**
- With butter: 48.88 ants
- Without butter: 38.12 ants

**By Bread Type:**
1. Whole Grain: 44.50 ants
2. Rye: 44.25 ants
3. Multi Grain: 43.00 ants
4. White: 42.25 ants

## 🔬 Methodology

### Data Collection
- **Sample Size**: 48 observations
- **Factors**: 3 independent variables (bread, topping, butter)
- **Response Variable**: Ant count

### Statistical Analysis
1. **Descriptive Statistics**: Mean, standard deviation, and distribution analysis
2. **Data Visualization**: Box plots, histograms, and interaction plots
3. **ANOVA**: Three-way analysis of variance
4. **Post-hoc Testing**: Tukey HSD for pairwise comparisons
5. **Effect Size**: Eta-squared calculations

## 🛠️ Technical Requirements

### Python Libraries
```python
pandas          # Data manipulation
matplotlib      # Basic plotting
seaborn         # Statistical visualizations
scipy           # Statistical functions
statsmodels     # Advanced statistical modeling
numpy           # Numerical computations
```

### Installation
```bash
pip install pandas matplotlib seaborn scipy statsmodels numpy
```

## 📊 Data Dictionary

| Variable | Type | Description | Values |
|----------|------|-------------|---------|
| `antCount` | Integer | Number of ants attracted | 18-76 |
| `bread` | Categorical | Type of bread used | Rye, Multi Grain, White, Whole Grain |
| `topping` | Categorical | Sandwich filling | Ham and gherkins, Peanut butter, Yeast spread |
| `butter` | Binary | Whether butter was applied | yes, no |

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/sandwich-ant-analysis.git
   cd sandwich-ant-analysis
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the analysis**
   ```bash
   jupyter notebook main.ipynb
   ```

## 📋 Analysis Steps

1. **Data Loading and Exploration**
   - Load CSV data
   - Check data types and missing values
   - Examine unique values

2. **Descriptive Statistics**
   - Overall statistics
   - Grouped statistics by factor

3. **Data Visualization**
   - Box plots for each factor
   - Interaction plots
   - Distribution histograms

4. **Statistical Analysis**
   - Three-way ANOVA
   - Model diagnostics
   - Post-hoc Tukey tests

5. **Effect Size Analysis**
   - Eta-squared calculations
   - Effect size interpretation

## 📝 Conclusions

1. **Topping is the most important factor** - Ham and gherkins attract significantly more ants than other toppings
2. **Butter increases attraction** - Sandwiches with butter attract ~10 more ants on average
3. **Bread type has minimal impact** - No significant differences between bread types

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍🔬 Author

[Your Name] - Statistical Analysis Project

---

*This project demonstrates comprehensive statistical analysis techniques including ANOVA, post-hoc testing, and effect size calculations.*
