# NISAR & Water‑Use for Flood Resilience

### Flint River (Georgia), Lumber & Waccamaw Rivers (North & South Carolina)

This repository integrates NASA–ISRO **NISAR** Synthetic Aperture Radar data with **Sentinel‑1/2**, **USGS 3DEP**, **NHDPlusV2**, **SSURGO soils**, and **USGS Water‑Use** datasets to map and analyze:

*   Flood extents (including **inundated vegetation** under canopy)
*   Riverbank **erosion & deposition** hotspots
*   **Turbidity** and suspended sediment (**SSC**) along river corridors
*   **Soil‑moisture anomalies** and flood pre‑conditioning
*   **Water‑use exposure** and resilience metrics for public supply, irrigation, industrial, and thermoelectric sectors

The project focuses on the **Flint River (GA)** and the **Lumber & Waccamaw Rivers (NC/SC)**—three systems with strong histories of flood impacts and geomorphic change.

***

## 🌎 Study Areas

**Primary AOIs**

*   **Flint River, Georgia** – long history of extreme flooding (e.g., Tropical Storm Alberto 1994), major riverine communities and agricultural withdrawals.
*   **Lumber River, NC/SC** – highly flood‑prone coastal plain river impacted by hurricanes Matthew (2016) and Florence (2018).
*   **Waccamaw River, NC/SC** – deeply inundated during 2016 & 2018 hurricanes; strong signal for floodplain hydrodynamics and sediment response.

AOI boundaries (HUC‑12s, river corridors, floodplains) are stored in:  
`/data/aoi/`

***

## 🚀 Project Objectives

1.  **Generate flood‑extent maps** using NISAR GCOV/GUNW & Sentinel‑1 OPERA RTC
2.  **Detect erosion/deposition** using SAR coherence change + planform migration metrics
3.  **Estimate turbidity/SSC** using Sentinel‑2 reflectance & red/red‑edge algorithms
4.  **Analyze soil‑moisture anomalies** using NISAR Level‑3 SM products
5.  **Quantify water‑use exposure** to flooding (HUC‑12 monthly withdrawals & county‑level data)
6.  **Produce decision‑ready layers** for hydrologists, planners, and resilience practitioners

***

## 📦 Repository Structure

    nisar-flood-resilience/
    ├─ README.md
    ├─ environment.yml
    ├─ LICENSE
    ├─ CITATION.cff
    ├─ data/
    │  ├─ aoi/                      # Flint, Lumber, Waccamaw AOIs (HUC-12s, buffers)
    │  ├─ raw/                      # Original downloads (NISAR, S1 RTC, S2, 3DEP, SSURGO, etc.)
    │  └─ processed/                # Cleaned, analysis-ready datasets
    ├─ notebooks/
    │  ├─ 01_download_asf_nisar.ipynb
    │  ├─ 02_flood_extent_nisar_s1.ipynb
    │  ├─ 03_erosion_coherence_banklines.ipynb
    │  ├─ 04_s2_turbidity_ssc.ipynb
    │  ├─ 05_soil_moisture_l3_anomalies.ipynb
    │  └─ 06_wateruse_exposure_metrics.ipynb
    ├─ src/
    │  ├─ io/                       # ASF/ARIA-tools wrappers
    │  ├─ flood/                    # SAR flood extent methods
    │  ├─ erosion/                  # Coherence, CCD, migration metrics
    │  ├─ watercolor/               # S2 turbidity/SSC
    │  ├─ soilmoisture/             # NISAR L3 soil-moisture tools
    │  └─ exposure/                 # Water-use intersect analyses
    ├─ outputs/
    │  ├─ maps/                     # GeoTIFF, COG outputs
    │  ├─ tables/                   # CSV/Parquet metrics
    │  └─ figures/
    └─ docs/
       ├─ methods/
       └─ results/

***

## 🛰 Data Sources Used

This project uses open, publicly available datasets from multiple agencies:

*   **NISAR** Level‑1/2/3 products
*   **Sentinel‑1** (OPERA RTC + ARIA/GUNW)
*   **Sentinel‑2** MSI reflectance
*   **USGS 3DEP** 1‑m LiDAR DEM tiles
*   **NHDPlusV2** flowlines, catchments, VAAs
*   **SSURGO/gNATSGO** soils (K‑factor, hydrologic groups, textures)
*   **USGS Water‑Use datasets**
    *   County‑level (2015)
    *   Monthly HUC‑12 (2000–2020 reanalysis)

Links to official portals are included in the **Data Access** section of the `docs/methods/` folder.

***

## 🧠 Methods Overview

### 1. Flood Mapping (SAR)

*   Radiometric terrain corrected (`RTC`) SAR (Sentinel‑1 + NISAR GCOV)
*   Log‑ratio backscatter change, coherence drops, vegetation‑penetrating inundation detection
*   HAND (Height Above Nearest Drainage) and 2D hydrodynamic cross‑checks

### 2. Erosion & Deposition

*   Coherence change detection (CCD) for bank retreat & fresh bars
*   Integration with historical centerlines and sinuosity/migration metrics
*   DEM of Difference (LiDAR epochs, when available)

### 3. Turbidity / SSC

*   Sentinel‑2 red & red‑edge algorithms
*   ML regression for SSC where in‑situ data exist
*   Longitudinal river profiles tied to NHDPlusV2 flowlines

### 4. Soil Moisture

*   NISAR Level‑3 SM retrievals
*   Spatial anomaly maps for flood pre‑conditioning analysis

### 5. Water‑Use Exposure

*   Intersection of inundation footprints with:
    *   Public supply service areas
    *   Withdrawal points & HUC‑12 monthly water‑use time series
*   Exposure metrics by sector, month, and watershed

***

## 🔧 Software & Environment

A complete Conda environment is defined in `environment.yml` and includes:

*   `geopandas`
*   `rasterio`, `rioxarray`, `xarray`
*   `asf_search`, `aria-tools`
*   `scikit-learn`
*   `shapely`, `pyproj`
*   `matplotlib`, `hvplot`, `geemap`
*   `pdal` (optional for LiDAR)

Install with:

```bash
conda env create -f environment.yml
conda activate nisar-flood
```

***

## 📊 Outputs

All generated products will be stored in `outputs/`:

*   **GeoTIFF / COG maps**: flood extents, turbidity, erosion hotspots, soil moisture
*   **Tables**: sediment indicators, bank‑change metrics, water‑use exposure
*   **Figures**: summary plots, longitudinal profiles, watershed dashboards
*   **Docs**: reproducible methods & final results

***

## 📑 Citation

If you use this repository or its methods, please cite:

    Thapa, P. (2026). NISAR + Water-Use for Flood Resilience:
    Flint River (GA), Lumber & Waccamaw Rivers (NC/SC).
    GitHub Repository.

***

## 🤝 Contributing

Contributions—code, documentation, issue reports, or analysis suggestions—are welcome.  
Please open an issue or submit a pull request following our contribution guidelines in `CONTRIBUTING.md`.

***

## 📬 Contact
YouTube: *learnsomethingtoday*

***
