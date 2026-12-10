# 3D Terrain & Topographic Elevation Analysis: Colosseum & Palatine Hill (Rome, Italy) 🏛️🗺️

## Project Overview
This project presents a 3D topographic and digital elevation model (DEM) analysis of the **Colosseum, Palatine Hill, and Roman Forum** in the historic core of Rome, Italy. Developed in **QGIS** using open-source European Space Agency (**ESA Copernicus**) elevation data and high-resolution satellite imagery, this study demonstrates how non-invasive geospatial remote sensing reveals the relationship between ancient urban planning and natural landscape morphology.

## Data Sources & Coordinate Reference System
- **Elevation Dataset:** ESA Copernicus 30m Digital Elevation Model (`Copernicus_DSM_COG_10_N41_00_E012_00_DEM`) — 1 arc-second (~30m spatial resolution) global digital surface model.
- **Base Satellite Imagery:** Google Hybrid Satellite & Road Overlay (XYZ Tiles).
- **Project Coordinate Reference System (CRS):** `EPSG:3857` (WGS 84 / Pseudo-Mercator) rendered at an analysis scale of `1:8000`.

## Technical Workflow & Methodology
1. **Data Ingestion & Georeferencing:** Imported the raw Copernicus 30m GeoTIFF elevation raster for Central Italy (`N41_E012`) into QGIS and aligned it with live satellite basemaps centered on the Piazza del Colosseo (`41.8902° N, 12.4922° E`).
2. **3D Hillshade Generation:** Computed a shaded relief raster using QGIS GDAL Terrain Analysis (`Raster -> Analysis -> Hillshade`) with a **Z-factor of 2.5** (vertical exaggeration) to accentuate subtle urban elevation gradients and ridge-to-valley transitions.
3. **Symbology & Visualization Styling:**
   - Applied **Singleband Pseudocolor** rendering using a continuous **Spectral** color ramp (mapping low-lying basins in cool blue/cyan tones and elevated hills in warm yellow/red tones).
   - Configured **Bilinear Resampling** to smooth 30m raster pixel transitions for continuous topographic visualization.
   - Blended the elevation relief layer at **55% Global Opacity** over Google Hybrid imagery to preserve architectural monument footprints beneath the terrain heatmap.

## Key Archaeological & Geo-Spatial Insights
- **Low-Lying Colosseum Basin:** The topographic heatmap clearly shows the **Colosseum (Flavian Amphitheatre)** situated within a low-elevation valley floor (rendered in cool blue/cyan), historically corresponding to the drained artificial lake (*Stagnum Neronis*) of Emperor Nero's *Domus Aurea*.
- **Elevated Palatine Hill Ridge:** Immediately west of the Colosseum, **Palatine Hill** (*Orti Farnesiani* / *Domus Flavia*) rises sharply in elevation (highlighted in warm red/orange tones), illustrating why Roman elites and emperors selected this naturally defensible high ground away from Tiber River flooding.
- **Heritage Conservation Relevance:** Mapping micro-topography around monumental ruins helps heritage specialists assess surface water runoff, drainage accumulation in sunken structures, and long-term environmental vulnerability without physical excavation.

## Tools & Technologies
- **GIS Software:** QGIS (macOS)
- **Data Formats:** GeoTIFF (`.tif`), QGIS Project (`.qgz`), High-Resolution Raster Export (`.png`)
- **Techniques:** Digital Elevation Modeling (DEM), Hillshade Relief Analysis, Pseudocolor Symbology, Bilinear Raster Resampling, Layer Opacity Blending.
