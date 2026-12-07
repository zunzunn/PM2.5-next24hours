# PM2.5 Next 24 Hours

An India-focused PM2.5 forecasting and public health advisory project. It uses hourly station measurements from the XKDR Forum India Air Quality API, builds station time series, generates 24-hour forecasts, and presents forecasts in a weather-style web dashboard.

## Project

- **Institution:** Dayananda Sagar College of Engineering, Department of Artificial Intelligence and Machine Learning
- **Course:** Community Project (BCP308), 2026–2027
- **Project:** Project 34 — Next-Day PM2.5 Forecast
- **Guide:** Prof. Ensteih Silvia

The project supports SDG 11 (Sustainable Cities and Communities), particularly target 11.6 on reducing cities’ environmental impact, including air pollution.

## Data source and scope

The primary source is the [XKDR Forum India Air Quality API](https://airquality.xkdr.org/), which provides station metadata and measurements collected from India's air quality monitoring network. The client requests hourly measurements using a station ID, pollutant/weather parameter, and date range. Results are cached locally to reduce repeat requests.

The dataset builder currently creates a **Bengaluru BTM Layout** hourly dataset for the default station `site_162` from 2024–2026 (the configured end date is 2026-11-08). The verification script requests 2025 and 2026. Other station measurements can be fetched and cached by the forecast service when requested. The project also contains the historical Beijing Multi-Site dataset; it is retained for a legacy benchmark/forecast path and is not the primary source for the Indian dashboard.

Core parameters include PM2.5, PM10, NO2, SO2, CO, Ozone, ambient temperature (AT), relative humidity (RH), wind speed (WS), and wind direction (WD), where available.

### Data processing

`backend/data/pipeline.py` pivots API records into a wide time series, aligns observations to an hourly grid, clips selected physically invalid negative values, and fills gaps using forward fill followed by expanding historical medians. The pipeline is intended to avoid future-data lookahead. The trainer then creates lagged and rolling PM2.5 features, time encodings, and targets for horizons +1 through +24 hours.

Model evaluation uses a chronological 70% train, 15% validation, and 15% test split. Feature scaling is fitted on the training partition. The training suite compares a diurnal persistence baseline, Random Forest, XGBoost, and a PyTorch LSTM using RMSE, MAE, and R². Results depend on the dataset and training run; see the generated files in `backend/ml/artifacts/` rather than treating historical numbers in this README as current results.

## Application

The app consists of a **Python standard-library HTTP server** and a **plain HTML/CSS/JavaScript frontend**. The server serves the files in `web/` and exposes JSON endpoints:

- `GET /api/health` — service health
- `GET /api/stations` — dashboard station list
- `GET /api/stations/all` — station geography data
- `GET /api/states` — state summary data
- `GET /api/forecast?station_id=site_162&model=lstm` — station forecast

Forecast inference loads station-specific model/scaler artifacts where present, or prepares data through the XKDR pipeline and trains/fine-tunes a station model. If the inference service cannot be imported, the server can fall back to `web/data/forecasts.json`.

The forecast dashboard maps predicted PM2.5 to the CPCB PM2.5 concentration bands defined in `backend/config.py`, and shows hourly forecasts and related advisory information. These concentration bands are used by this app as a presentation aid; they are not a substitute for an official CPCB AQI reading.

## Repository layout

```text
backend/
  config.py                 API configuration and CPCB bands
  server.py                 HTTP API and static web server
  data/
    xkdr_client.py          XKDR API client, retry and response cache
    pipeline.py             hourly alignment, quality control, imputation
    dataset_builder.py      Bengaluru historical dataset builder
  ml/
    features.py             time-series features and multi-horizon targets
    models.py               persistence, tree models, and LSTM
    trainer.py              chronological training and evaluation
    forecast_service.py     station-specific forecast inference
    artifacts/              model weights, scalers, metrics, and metadata
data/
  india_xkdr/               curated India measurements and station metadata
  beijing_multisite/        legacy Beijing benchmark data
scripts/                    data/model verification scripts
web/                        HTML, CSS, JavaScript, and dashboard data
outputs/                    generated project figures
```

## Setup and run

Use Python 3 and install the packages imported by the backend and training scripts (`pandas`, `numpy`, `requests`, `scikit-learn`, `joblib`, and `torch`; training tree models also uses `xgboost`). There is no dependency lockfile in the repository, so install compatible versions for your environment.

1. Create a local `.env` file in the repository root and set your own XKDR API credentials:

   ```dotenv
   XKDR_API_KEY=your_api_key
   XKDR_API_BASE=https://airquality.xkdr.org/v1
   ```

2. Build the Bengaluru dataset from the API:

   ```bash
   python3 -m backend.data.dataset_builder
   ```

   The default builder requests 2024, 2025, and 2026. The API key must have access to the requested station and historical data.

3. Train and evaluate the baseline and ML models:

   ```bash
   python3 -m backend.ml.trainer
   ```

   This reads `data/india_xkdr/bengaluru_hourly.csv` and writes model artifacts under `backend/ml/artifacts/`.

4. Start the dashboard server:

   ```bash
   python3 backend/server.py 8000
   ```

   Open <http://localhost:8000/> or <http://localhost:8000/dashboard.html>.

## Verification scripts

```bash
python3 scripts/test_xkdr_client.py
python3 scripts/verify_milestone_1.py
python3 scripts/verify_milestone_2.py
```

These scripts include live API access and dataset/model generation. The milestone 1 script rebuilds the Bengaluru dataset; the milestone 2 script trains models and checks generated artifacts. They require the relevant dependencies, API access, and sufficient runtime.

## Health advisory bands

The dashboard uses these PM2.5 concentration intervals from `backend/config.py`:

| Category | PM2.5 (µg/m³) | App advisory |
|---|---:|---|
| Good | 0–30 | Minimal health impact |
| Satisfactory | 30.1–60 | Minor discomfort possible for sensitive people |
| Moderate | 60.1–90 | Risk for people with lung/heart conditions |
| Poor | 90.1–120 | Limit prolonged or strenuous outdoor activity |
| Very Poor | 120.1–250 | Avoid strenuous outdoor activity; protect sensitive groups |
| Severe | Above 250 | Avoid outdoor exposure where possible |

## Team

| Name | USN | Project role |
|---|---|---|
| Shourya | 1DS25AI098 | Team lead; architecture, modeling, integration |
| Pravar Singh | 1DS25AI074 | Data acquisition and preprocessing |
| Shubham Pant | 1DS25AI103 | Feature engineering and persistence baseline |
| Shubham Sharma | 1DS25AI104 | Advisory logic, evaluation, documentation |

## License

The project documentation describes this academic project as MIT licensed. See the repository license file when available.
