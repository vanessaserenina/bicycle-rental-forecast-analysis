# Bicycle Rental Demand Forecast

**Forecast the next 50 days of bicycle rental demand to plan availability and maintenance.**

[Run the notebook](#run-the-notebook) · [Data and validation](#data-and-workflow) · [Forecast results](#results)

## Workflow

The notebook checks 730 daily records, compares moving-average and autoregressive models with expanding-window validation, and evaluates them on a held-out 50-day period. It then refits the selected model on all observations and generates a new 50-day forecast with prediction intervals.

## Example walkthrough

Use the forecast to find when predicted rentals first pass **5,000 per day**. The notebook forecast crosses that level on **19 January 2020**, following a quieter first week of January. Inspect the 95% prediction interval before using the point forecast to plan capacity.

## Project files

| File | Contents |
| --- | --- |
| [main.ipynb](main.ipynb) | Data checks, exploratory analysis, model comparison, diagnostics, and the 50-day forecast |
| [day.csv](day.csv) | Daily rental counts, calendar fields, and weather measurements |

## Run the notebook

From the project folder, install the Python dependencies and open the notebook in JupyterLab.

```bash
python -m pip install jupyterlab numpy pandas matplotlib statsmodels
python -m jupyterlab main.ipynb
```

Select **Restart Kernel and Run All Cells**. Keep `day.csv` beside `main.ipynb` so the notebook can load it by its relative path. The notebook displays forecasts, prediction intervals, and plots in its output cells.

## Data and workflow

The supplied CSV contains 730 daily observations from 1 January 2018 to 31 December 2019. The target, `cnt`, is the total number of casual and registered rentals each day.

1. **Preprocess and explore.** Parse dates, check for missing or duplicate records, verify rental totals, and derive weekday and working-day fields from the date and holiday flag. Use the initial 480 days to explore demand by month, season, weather, and day type. Rentals averaged about 3,960 on clear or partly cloudy days and 1,665 on days with light rain or snow in this window.
2. **Compare models.** Use stationarity and autocorrelation diagnostics to guide candidate selection. Compare a 28-day simple moving average with unadjusted ARIMA(1,1,1), Adjusted AR(7), and two adjusted ARIMA models. The adjusted models subtract a 21-day centred mean of historical rentals shifted by 364 days, fit the remaining series, and add the reference back to the forecast. The models use historical rental counts. Weather and calendar fields are used for exploratory analysis.
3. **Validate and test.** Start with 480 training days, then expand the training window across four consecutive 50-day validation periods. Select the model with the lowest pooled validation RMSE and evaluate the candidates on the final 50 days, from 12 November to 31 December 2019.
4. **Forecast demand.** Refit the selected model on all 730 observations and generate daily forecasts and 95% prediction intervals from 1 January to 19 February 2020.

## Results

RMSE is measured in daily rentals. The table shows the values recorded in the notebook.

| Model | Validation RMSE | Held-out test RMSE |
| --- | ---: | ---: |
| **Adjusted AR(7)** | **1,187.75** | 1,765.65 |
| Adjusted ARIMA(1,1,2) | 1,224.29 | **1,642.60** |
| Adjusted ARIMA(1,1,1) | 1,225.58 | 1,660.98 |
| 28-day simple moving average | 1,260.20 | 2,353.02 |
| ARIMA(1,1,1) | 1,346.07 | 2,264.75 |

Adjusted AR(7) was selected on validation RMSE. On the held-out test, it overpredicted by about 1,055 rentals per day on average, and its 95% prediction interval covered 39 of the 50 days. Adjusted ARIMA(1,1,2) had the lowest test RMSE.

The final forecast rises from 2,971 rentals on 1 January to 5,839 on 19 February and first exceeds 5,000 daily rentals on 19 January. The report proposes scheduling maintenance and testing small promotions during the quieter first week of January, then preparing extra capacity as demand rises. Recent rentals and station-level availability can guide where to move bicycles.
