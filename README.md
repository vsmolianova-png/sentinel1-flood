# sentinel1-flood

Flood mapping from Sentinel-1 radar in Google Earth Engine, using a globally trained water classifier and a seasonal-baseline change detector.

**Live app:** https://flood-detection-model-503519.projects.earthengine.app/view/flood-anomaly-mapper

Draw or type a bounding box, pick an event window, and the app returns a flood extent map with area statistics.

## What problem this solves

Optical satellites cannot see through the cloud that accompanies a flood. Sentinel-1 is a radar satellite, so it images through cloud and at night, which makes it the practical sensor for mapping a flood while it is happening.

The difficulty is that radar does not simply show water as dark. Open water is dark because the radar pulse reflects away from the sensor, but water standing under vegetation is often *brighter* than dry ground, because the pulse bounces off the water surface and then off the trunks and stems back toward the satellite. A single dark-pixel threshold therefore misses a large share of a real flood.

## Method

The pipeline runs in two stages.

**Stage one, a water classifier.** A random forest (200 trees) is trained on Sentinel-1 VV and VH backscatter plus derived texture, ratio and difference bands, with SRTM slope and MERIT Hydro height-above-nearest-drainage as terrain context. Labels come from the JRC Global Surface Water dataset, with deliberately chosen desert regions added as hard negatives so the model learns that dry, smooth ground is not water.

**Stage two, change against a seasonal baseline.** Knowing where water is on the day of a flood is not the same as knowing what is flooded, because rivers, lakes and seasonal wetlands are wet normally. The pipeline therefore builds a radar baseline for the same calendar window in prior years, giving an expectation of what that place looks like when nothing unusual is happening, and reports the departure from it.

Both stages run over whatever area and window the user supplies, so the method is not tuned to one site.

## Results

The classifier was tested on ground it was never trained on:

| Metric | Value |
|---|---|
| Internal overall accuracy | 98.3 % (kappa 0.964) |
| Held-out region (Georgian Bay) | 96.1 % (kappa 0.921) |
| Water recall | 99.8 % |
| False water in desert hard negatives | 0.4 % |

Variable importance put the two radar polarisations and their texture at the top, and height-above-nearest-drainage last, which contradicts the usual assumption that terrain is what separates water from land.

The full pipeline was then run on the June 2022 Sylhet and Sunamganj flood in Bangladesh, which produced a refined flood extent of 4,502 km² across an imaged area of 10,742 km². Parcel-level validation against Fields of The World cropland boundaries scored 162,903 parcels and found 85.3 % of scored cropland area flooded.

Six further events were run to test whether the method generalises: the Indus valley in Pakistan (2022), the Sudd in South Sudan (2021), Lismore in Australia (2022), Rio Grande do Sul in Brazil (2024), the Ahr valley in Germany (2021), and Derna in Libya (2023). The large alluvial floods were mapped well. The narrow, fast, steep-terrain events were not, and the reason is informative: the slope mask that suppresses radar shadow also suppresses the gorges where those floods actually sat.

## Repository contents

Earth Engine stores scripts without file extensions. Every file here is JavaScript for the Earth Engine Code Editor.

| File | Purpose |
|---|---|
| `b1` | Trains and evaluates the water classifier, exports accuracy statistics and variable importance |
| `b3coverageandchange` | Coverage audit and change detection against the long-term water record |
| `b3final` | Final change-detection run |
| `b4n` | Comparison against the radar seasonal baseline |
| `b5anomalybaseline` | Per-year baseline audit and the anomaly threshold sweep |
| `flood_app` | Source of the published Earth Engine App |
| `b2diagnostic`, `filenumbertwo`, `flood`, `baselineavailabilityscan`, `UntitledFile` | Diagnostic and intermediate scripts kept for provenance |

## Running it

The scripts require a Google Earth Engine account. Paste a file into the [Earth Engine Code Editor](https://code.earthengine.google.com/) and run it, or use the hosted app above, which needs no account setup beyond signing in.

## Data sources

- Sentinel-1 Ground Range Detected, `COPERNICUS/S1_GRD`
- JRC Global Surface Water, `JRC/GSW1_4/GlobalSurfaceWater`
- MERIT Hydro height-above-nearest-drainage, `MERIT/Hydro/v1_0_1`
- SRTM 30 m digital elevation model, `USGS/SRTMGL1_003`
- Fields of The World cropland parcel boundaries, for validation

## Known limitations

- Steep terrain is masked to suppress radar shadow and layover, which also removes genuine floods confined to valleys and gorges.
- The seasonal baseline depends on how many prior-year scenes exist for the same orbit. Some sites have only four usable scenes, which makes the expectation noisy.
- Dense papyrus swamp is effectively invisible to the classifier, although the change-detection stage still recovers the flood signal there.
- Reported areas are sensitive to the anomaly threshold. Scattered, speckly detections that collapse as the threshold rises are usually damp ground rather than standing water.
