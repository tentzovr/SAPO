# Humboldt Current Indicator System - SAPO

A multi-source, multi-hazard decision intelligence platform for the Humboldt Current System (HCS) called SAPO (Sistema de Alerta, Prediccion, y Observacion) — one of the world's most productive and climatically sensitive marine ecosystems, spanning the Pacific coasts of Ecuador, Peru, and Chile.

This system integrates real-time and archival data from atmospheric, oceanographic, and biological sources into a unified suite of interactive indicators designed to support fisheries management, climate risk assessment, and early warning across the HCS region.

---

## Why This Exists

The Humboldt Current System supports roughly 20% of global wild fish catch, is subject to dramatic interannual variability driven by ENSO and the Pacific Decadal Oscillation, and spans three countries with independent scientific institutions that have historically operated in data silos. Understanding the state of this system — and communicating it clearly to decision-makers — requires integrating signals across scales: from basin-wide climate modes to port-level wind turbulence to species-specific reproductive indicators.

This project was developed in support of the Environmental Defense Fund's Humboldt Current System initiative SAPO (sapohumboldt.org), which brings together fishery research institutions from Ecuador, Peru, and Chile around a shared early warning and prediction framework.

---

## System Architecture

The indicator system is organized into three tiers that reflect the causal chain from large-scale climate forcing to ecological response:

```
TIER 1: Climate Drivers
    Basin-scale atmospheric and oceanic indices that set the background
    state for the HCS. These are the upstream forcing signals.

        ↓

TIER 2: Physical Ocean State
    Regional observations of sea level, sea surface temperature, and
    wind-driven upwelling — the physical response to climate forcing
    that directly shapes the marine environment.

        ↓

TIER 3: Ecological Response
    Biological indicators — biomass, landings, and reproductive state —
    that reflect how fish populations are responding to the physical environment.
```

Each notebook in the system produces two outputs: an interactive time series visualization and a gauge indicator showing where the current value sits relative to the historical distribution. Together, these outputs are designed to be legible to both scientists and non-scientific decision-makers.

---

## Indicators

### Tier 1 — Climate Drivers

| Notebook | Indicator | Description | Data Source |
|---|---|---|---|
| `plotODP.ipynb` | Pacific Decadal Oscillation (PDO) | Leading mode of SST variability in the North Pacific; modulates ENSO teleconnections to the HCS on decadal timescales | NOAA NCEI ERSSTv5 (live API) |
| `plotMEIv2.ipynb` | Multivariate ENSO Index v2 (MEI) | Combined atmospheric-oceanic ENSO index; most comprehensive single measure of El Niño / La Niña state | NOAA PSL (live API) |
| `plotICEN.ipynb` | Coastal El Niño Index (ICEN) | 3-month running mean of Niño 1+2 SST anomalies; most directly relevant ENSO index for the Peru/Ecuador coast | NOAA PSL (live API) |
| `plotINO.ipynb` | Oceanic Niño Index (ONI) | Detrended Niño 3.4 SST anomaly; NOAA's standard ENSO diagnostic | NOAA CPC (live API) |
| `plotATSM.ipynb` | Regional SST Anomaly | Latitude/longitude-weighted area-average SST anomaly calculated against a 1982–present climatology using OISST; includes land masking | NOAA OISST (local NetCDF) |

### Tier 2 — Physical Ocean State

| Notebook | Indicator | Description | Data Source |
|---|---|---|---|
| `plotNDM.ipynb` | Sea Level Anomaly — Arica | Monthly sea level anomaly (anomaly relative to climatological mean) at Arica, Chile — a key indicator of coastal Kelvin wave propagation during ENSO events | UH Sea Level Center (OPeNDAP) |
| `plotANDM_sealevel.ipynb` | Sea Level + Trend — Arica, Libertad, Talara | Detrended sea level anomaly at three HCS tide gauge stations (Arica-Chile, La Libertad-Ecuador, Talara-Peru); linear trend removal isolates interannual variability from long-term sea level rise signal | UH Sea Level Center (OPeNDAP) |
| `plotTURB_Arica.ipynb` | Wind Turbulence — Arica | Monthly wind turbulence proxy (proportional to u³, the wind power density) derived from Chilean meteorological station observations at Arica; indicator of upwelling-favorable wind forcing | Chilean Met Station (CSV) |
| `plotTURB_Meteoblue.ipynb` | Wind Turbulence — Pisco, La Libertad, Talara | Wind turbulence proxy computed simultaneously across three Peruvian/Ecuadorian ports using Meteoblue reanalysis wind data; enables cross-site comparison of upwelling forcing | Meteoblue reanalysis (CSV) |

### Tier 3 — Ecological Response

| Notebook | Indicator | Description | Data Source |
|---|---|---|---|
| `plotBIOMASA.ipynb` | Fish Biomass | Annual biomass estimates (tonnes) by species, region, and country; log-scale multi-series visualization enables cross-species comparison across Ecuador, Peru, and Chile | Institutional fishery data (CSV) |
| `plotD.ipynb` | Landings (Desembarques) | Annual fish landings by species, region, and country; log-scale time series with interactive filtering | Institutional fishery data (CSV) |
| `plotIGS.ipynb` | Gonadosomatic Index (IGS) | Reproductive condition index (gonad weight as % of body weight) by species and region; early indicator of spawning activity and population reproductive state | Institutional fishery data (CSV) |

---

## Data Sources & Access

### Live API sources (no download required)
The following notebooks pull data directly at runtime — no local files needed:

- **NOAA NCEI ERSSTv5 PDO Index**: `https://www.ncei.noaa.gov/pub/data/cmb/ersst/v5/index/ersst.v5.pdo.dat`
- **NOAA PSL Niño 1+2 Anomaly**: `https://psl.noaa.gov/gcos_wgsp/Timeseries/Data/nino12.long.anom.data`
- **NOAA CPC Niño 3.4 Detrended**: `https://origin.cpc.ncep.noaa.gov/products/analysis_monitoring/ensostuff/detrend.nino34.ascii.txt`
- **UH Sea Level Center (OPeNDAP)**: Tide gauge records accessed via `xarray.open_dataset()` over OPeNDAP

### Local data files (place in `data/`)
The following notebooks require local data files that are not included in this repository due to size or institutional data sharing agreements:

| File | Used by | How to obtain |
|---|---|---|
| `sst.mon.mean.nc` | `plotATSM.ipynb` | NOAA OISST v2.1: [https://psl.noaa.gov/data/gridded/data.noaa.oisst.v2.html](https://psl.noaa.gov/data/gridded/data.noaa.oisst.v2.html) |
| `lsmask.oisst.nc` | `plotATSM.ipynb` | NOAA OISST land-sea mask (same source as above) |
| `Biomasa.csv` | `plotBIOMASA.ipynb` | IMARPE / IFOP / IPIAP institutional data |
| `Desembarques.csv` | `plotD.ipynb` | IMARPE / IFOP / IPIAP institutional data |
| `IGS.csv` | `plotIGS.ipynb` | IMARPE / IFOP / IPIAP institutional data |
| `180005_XXXX_Viento_.csv` | `plotTURB_Arica.ipynb` | Dirección Meteorológica de Chile |
| `MeteoblueWind/dataexport*.csv` | `plotTURB_Meteoblue.ipynb` | Meteoblue historical reanalysis export |

---

## Installation

```bash
git clone https://github.com/tentzovr/SAPO.git
cd humboldt-indicator-system
pip install -r requirements.txt
jupyter notebook
```

### Requirements
```
pandas
numpy
xarray
netCDF4
scipy
plotly
requests
jupyter
```

---

## Technical Notes

**Fill value handling**: NOAA fixed-width data files use `99.99` and `-999.00` as fill values. All notebooks filter these before analysis.

**Sea level trend removal**: The `plotANDM_sealevel` notebooks fit and remove a linear trend from the raw sea level record using `numpy.polyfit` before computing anomalies, isolating interannual variability from the long-term sea level rise signal.

**Wind turbulence proxy**: Wind turbulence is computed as u³ (the cube of wind speed at 10m), which is proportional to wind power density and is a standard proxy for turbulent mixing energy in the upper ocean. Monthly means are computed from sub-monthly observations.

**Weighted area averaging (ATSM)**: SST anomalies are computed using cosine-latitude weighting to account for the convergence of meridians at higher latitudes, following standard practice for regional climate indices.

**Gauge indicators**: Each variable is summarized as a gauge/speedometer visualization showing where the most recent 3–5 year mean sits relative to the full historical distribution, enabling rapid state assessment without requiring interpreta tion of the underlying time series.

---

## Background

This work was developed as part of the Environmental Defense Fund's Humboldt Current System climate resilience initiative SAPO, a transboundary capacity-building effort connecting fishery science institutions in Ecuador (IPIAP), Peru (IMARPE), and Chile (IFOP) around a shared early warning and prediction framework for the region's critical small pelagic fisheries (anchovy, sardine, jack mackerel).

The Humboldt Current System is among the world's most ENSO-sensitive marine ecosystems. Sea surface temperature anomalies of even 1–2°C during El Niño events can trigger dramatic shifts in species distribution, spawning timing, and biomass — with direct consequences for fishing communities and national economies that depend on this fishery.

---

## Author

**A. Brad Parks, P.E.**
Marine & Atmospheric Scientist | Environmental Data Engineer
Berlin, MD | bparks@vueloaustral.com

*M.S. Meteorology & Physical Oceanography — University of Miami, Rosenstiel School of Marine and Atmospheric Science*
