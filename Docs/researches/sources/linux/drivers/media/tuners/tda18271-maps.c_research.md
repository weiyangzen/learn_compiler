# Research: sources/linux/drivers/media/tuners/tda18271-maps.c

## Purpose
This file contains lookup tables and mapping helpers for TDA18271 C1/C2 PLL setup, RF band selection, gain taper, RF calibration, image-rejection measurement, thermometer decoding, RF tracking calibration templates, and default standard maps.

## Important APIs/Data Structures
- `struct tda18271_pll_map` maps LO maximums to PLL post-divider and divider values.
- `struct tda18271_map` maps RF maximums to byte values for filters and calibration fields.
- `struct tda18271_map_layout` groups the table set for a chip revision.
- `tda18271_lookup_pll_map()` and `tda18271_lookup_map()` perform bounded table lookup by frequency.
- `tda18271_assign_map_layout()` selects C1 or C2 maps, default standard map, and RF calibration state template.
- `tda18271_lookup_thermometer()`, `tda18271_lookup_cid_target()`, and `tda18271_lookup_rf_band()` support calibration algorithms in `tda18271-fe.c`.

## Control Flow
The file is table-driven. Attach-time code calls `tda18271_assign_map_layout()` after chip ID detection. Later, common calculation helpers call lookup functions to convert target frequencies into register bytes. C2 RF calibration uses CID targets and RF-band templates to find calibration points and later uses the stored RF calibration state for temperature compensation and curve interpolation.

## Dependencies
The file depends on `tda18271-priv.h` for private state, map type enum, debug macros, and public standard-map types. It assumes frequency inputs are in Hz while most table maxima are stored in kHz and multiplied during lookup.

## Integration Points
The maps are consumed by both `tda18271-common.c` and `tda18271-fe.c`. Default `tda18271_std_map` instances are copied into private state and may be partially overridden by board config through `tda18271_update_std_map()`.

## Risks
The tables encode hardware characterization constants; incorrect ordering or terminal zero entries can produce out-of-range or wrong register values. Frequency unit conversion is easy to misuse. C1 has no `rf_cal_dc_over_dt` table, while C2 does; callers must respect revision-specific layouts. `BUG_ON(!priv->maps)` means lookup before map assignment is fatal.

## Test/Build Signals
Build signals include successful linkage of lookup symbols. Runtime signals include map debug output under `DBG_MAP`, no `-ERANGE` for supported frequencies, correct standard map values after assignment, and successful RF calibration over all RF-band template entries.
