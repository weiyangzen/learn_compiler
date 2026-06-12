# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/dss_features.c

## Purpose
This file is the SoC capability database for the OMAP DSS subsystem. It describes register field layouts, feature flags, manager and overlay counts, supported displays and outputs, color modes, overlay capabilities, clock-source names, numeric parameter ranges, rotation support, and FIFO/burst units for supported OMAP/AM/DRA DSS versions.

## Important APIs/Data Structures
`struct omap_dss_features` points at all capability tables for one DSS version. Supporting tables use `struct dss_reg_field` and `struct dss_param_range`. `omap_current_dss_features` is the selected active table after `dss_features_init()`.

Public query APIs include manager/overlay count getters, min/max parameter getters, supported display/output/color mode getters, `dss_feat_get_overlay_caps()`, `dss_feat_color_mode_supported()`, `dss_feat_get_clk_source_name()`, buffer and burst unit getters, `dss_has_feature()`, `dss_feat_get_reg_field()`, `dss_feat_rotation_type_supported()`, and `dss_features_init()`.

## Control Flow
Initialization chooses a feature table based on `enum omapdss_version`. After that, all callers dereference `omap_current_dss_features` to answer capability questions. `dss_has_feature()` linearly searches the selected feature-list array. Register field lookup validates the field id with `BUG_ON()` and returns start/end bit positions. Numeric getters return entries from the selected `dss_params` array.

## Dependencies
The file depends on public omapfb DSS enums and bitmasks, private DSS logging from `dss.h`, and feature enum declarations from `dss_features.h`. It is consumed by DSS core, DISPC, DSI, DPI, HDMI, overlays, and managers to branch on hardware capabilities and limits.

## Integration Points
DSS core calls `dss_features_init()` during broader omapdss version setup outside this file, and then `dss.c` uses feature queries for clock mux field locations, SDI availability, fck maxima, LCD clock source behavior, and DPI regulator/clock choices. DSI uses feature flags for PLL power quirks, DSI VC register layout, lane/PHY behavior, and clock limits. Overlay and manager code use color, scaling, FIFO, and rotation capabilities.

## Risks
The active table must be initialized before any query; otherwise all getters dereference a null pointer. Arrays are indexed directly by enum values, so enum/table drift can produce wrong capabilities or out-of-bounds access. DRA7 maps to the OMAP5 feature table in `dss_features_init()`, so DRA7-specific differences must be represented elsewhere or they are lost. Source snapshots show a duplicated `.supported_displays` initializer in the OMAP2 table, which is a compiler warning or error depending on flags and should be treated as a build signal.

## Test and Build Signals
Build all supported SoC configurations and watch for duplicate initializer, enum index, and missing initializer warnings. Runtime/unit-style validation should verify that each omapdss version selects the expected manager/overlay counts, display/output masks, clock-source names, fck and DSI limits, register field positions, feature flags, color modes, rotation support, and FIFO units.
