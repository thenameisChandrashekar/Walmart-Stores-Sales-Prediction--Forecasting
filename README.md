# Walmart Store Sales Forecasting

Forecasts Walmart's total weekly sales from 143 weeks of history, February 2010 to October 2012, and compares three forecasting methods.

![Weekly sales forecast with Prophet](docs/forecast.png)

*Prophet forecast. Dots are actual weekly sales, the line is the model and the shaded area is its likely range. The two peaks are the year-end holidays.*

## What it does

1. **Explore:** plots weekly sales and moving averages to show the trend and the holiday peaks.
2. **Prepare:** applies a log and takes differences to make the series steady.
3. **Prophet:** learns the yearly pattern and forecasts three years ahead.
4. **ARIMA:** tries combinations of settings and keeps the one with the lowest AIC, (1, 1, 1).
5. **Exponential smoothing:** a simple method for comparison.

```mermaid
flowchart LR
    A[Weekly sales] --> B[Explore trend<br/>and seasons]
    B --> C[Log and difference]
    C --> D[ARIMA]
    B --> E[Prophet]
    B --> F[Exponential smoothing]
```

## Findings

- Sales are fairly flat through the year, with sharp peaks in the weeks before Christmas and around Thanksgiving.
- Prophet picks up those yearly peaks. The chosen ARIMA model has no seasonal part, so its forecast levels off.

![Moving averages](docs/moving-averages.png)

## Tech stack

Python, pandas, Prophet, statsmodels, Matplotlib

## Run it

Open `Walmart Stores Sales Prediction- Forecasting.ipynb` in Jupyter. The data files are in this repository and come from the Walmart sales competition on Kaggle.
