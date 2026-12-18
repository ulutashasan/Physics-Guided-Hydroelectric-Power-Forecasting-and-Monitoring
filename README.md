# Physics-Guided Hydroelectric Power Forecasting and Monitoring with Leakage-Free Ensembles and Residual Anomaly Detection

Code accompanying the manuscript submitted to *Electronics* (MDPI), manuscript ID electronics-4727645 (under revision).

**Authors:** Osman Dikmen, Hasan Ulutaş, Muhammet Emin Şahin, Mücella Özbay Karakuş, Erdal Özbay

## Overview
The study forecasts the daily net production of the Hasanlar hydropower plant (Düzce, Türkiye; 9.35 MW, reservoir-fed) and monitors its turbine efficiency from ten years of daily operating records (2014–2023, 2,954 recorded days, 30 variables).

1. **Leakage taxonomy.** A variable may be used as a forecasting input only if its daily record is closed before the forecast is issued. Turbine discharge, net head, efficiency and related variables are recorded together with production (Class L) and are never used as inputs. Meteorological, reservoir and inflow observations up to the forecast origin (Class S) and features derived from them (Class E) are admissible.
2. **Physics-guided forecasting.** PI-XGBoost receives energy terms derived from the turbine equation, with quantities known at the origin and limits set by design discharge and installed capacity, plus a reservoir water balance, and its response is constrained to physically signed directions. PI-LSTM uses the same terms as inputs and an auxiliary head supervised with measured efficiency, discharge and head (used as training targets only). The two are combined with a validation-calibrated weight (Blend). A conventional XGBoost + LSTM ensemble built with the same rule isolates the effect of physics.
3. **Physics-residual monitoring.** The turbine equation applied to same-day data flags candidate low-efficiency days against regime-specific references.

## Main results (test years 2022–2023, 584 days)
| Result | Value |
|---|---|
| Apparent MAE reduction from same-day (leaking) variables, XGBoost | 76% (not attainable in operation) |
| Blend at t + 1 | MAE 11.20 MWh/day, RMSE 19.21 MWh/day, R² = 0.915 |
| Blend RMSE relative to persistence, t + 1 to t + 7 | 15–30% lower |
| Physics in XGBoost (PI-XGBoost vs XGBoost), t + 2 to t + 6 | 5–9% lower MAE (Holm-adjusted p < 0.05) |
| Monitoring | 157 candidate days (5.3%); estimated production gap 30–163 MWh per year, not verified against maintenance records |

The physics design was selected on rolling folds before 2022 and then frozen. A rolling-origin evaluation over 2018–2023 is also reproduced; its first four years were used for design selection, so it serves as a consistency check across years.

## Data
The plant record belongs to the operator and is **not distributed** with this repository. It is available from the corresponding author on reasonable request, subject to the operator's permission.

The code expects one Excel file with one row per day and 30 columns in the following order (the date is read day-first):

```
DATE, T_air, RH, WS_avg, WS_max, T_min, T_max, T_dew, PRECIP, T_ground,
LAKE_ELEV, LAKE_VOL, WATER_USED, INFLOW, FLOW_BALANCE, UNIT_WATER, FLOW_PER_MWH,
VOL_TO_SPILL, ELEV_DIFF, SPILL_VOL, EVAP, Q_turbine, Q_inflow, TAIL_ELEV,
HEAD_LOSS, G, Q_equiv, NET_HEAD, ETA, PROD
```

Set its path in the environment variable `HES_DATA`.

## Installation
```
pip install -r requirements.txt
```
`requirements.txt` lists the package versions used for the reported results.

## Running
```
HES_DATA=/path/to/plant_record.xlsx sh run_all.sh
```
The complete run takes several hours on two CPU cores. Intermediate results are written as `.pkl`, `.json` and `.txt` files in the working directory and figures in `figs/`.

## Files
| File | Content |
|---|---|
| `hes_core.py` | Data loading on the calendar grid, Class E features, physics terms, constants estimated on training years only, paired Diebold–Mariano test (Newey–West) |
| `audit.py` | Causality check: corrupts all records after the forecast origin and confirms that no input changes |
| `dev1.py` | Selection of the physics design on rolling folds before 2022 |
| `conf.py`, `tabfin.py` | XGBoost and PI-XGBoost, horizons 1–7, ablation of the physical components |
| `seq.py`, `seqfin.py`, `seqadd.py` | LSTM, PI-LSTM and the LSTM ablation |
| `seqroll.py`, `rollfin.py` | Rolling-origin evaluation 2018–2023 |
| `baselines.py`, `tft_model.py` | Temporal Fusion Transformer and PINN-style MLP baselines |
| `sar.py`, `rest.py` | SARIMA, seasonal persistence, same-day regression and regime-specific models |
| `lky.py` | Leakage-augmented LSTM (Class L inputs added) |
| `side.py` | Meter-error sensitivity and clustering comparison (GMM, K-means, Fuzzy C-means, DBSCAN) |
| `monfin.py` | Regime detection and physics-residual monitoring |
| `final.py` | Ensembles, paired tests with Holm correction, final tables |
| `figs3.py`, `shapfig.py` | Multi-horizon, rolling-origin and TreeSHAP figures |
| `timing.py` | Computational cost |
| `style.py` | Figure style |

## Reproducibility notes
- Training 2015–2020, validation 2021, test 2022–2023; every model is evaluated on the same 584 test days.
- All inputs are dated at or before the forecast origin; only calendar variables refer to the target day.
- Stochastic models are trained with ten seeds unless stated otherwise; results are reported as mean ± standard deviation, and comparisons use seed-averaged forecasts.

## Funding
Scientific and Technological Research Council of Türkiye (TÜBİTAK), Project No. 125E546; Scientific Research Projects Coordination Unit of Fırat University, Project No. MF.26.168.

## Citation
The citation will be added when the article is published.

## Contact
Data requests: Osman Dikmen (corresponding author), osmandikmen@duzce.edu.tr
Code: Hasan Ulutaş, hasan.ulutas@yobu.edu.tr
