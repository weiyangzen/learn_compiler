# Research: sources/linux/drivers/gpu/drm/panel/panel-leadtek-ltk050h3146w.c

## Purpose
This driver supports several Leadtek 5-inch 720x1280 MIPI-DSI panels: `ltk050h3146w`, `ltk050h3146w-a2`, and `ltk050h3148w`. It uses per-compatible descriptors to select timing, DSI mode flags, and vendor init sequence.

## Important APIs/data structures
`struct ltk050h3146w` holds the DRM panel, reset GPIO, `vci` and `iovcc` regulators, device pointer, and selected `struct ltk050h3146w_desc`. The descriptor provides a fixed `drm_display_mode`, DSI `mode_flags`, and an init function. The A2 path has page-selection helpers (`ltk050h3146w_a2_select_page()`, `ltk050h3146w_a2_write_page()`) and page-specific command arrays.

## Control flow
`ltk050h3146w_probe()` allocates the panel, obtains descriptor data, requests reset and regulators, sets four-lane RGB888 DSI parameters from the descriptor, attaches a DT backlight, registers the panel, and attaches to DSI. `prepare()` enables `vci` then `iovcc`, toggles reset, runs the selected init function, exits sleep, waits 120 ms, sends display-on, and waits 50 ms. `unprepare()` sends display-off and sleep-in, then disables regulators. `get_modes()` duplicates the descriptor mode.

## Dependencies
Dependencies include DRM panel/mode APIs, MIPI DSI multi-context write helpers, required `vci` and `iovcc` regulators, optional reset GPIO, and `drm_panel_of_backlight()`.

## Integration points
The module is a `mipi_dsi_driver` named `panel-leadtek-ltk050h3146w`. It binds through three compatible strings and exposes `DRM_MODE_CONNECTOR_DSI`. DSI host configuration is descriptor-driven, allowing variant-specific sync-pulse and burst flags.

## Risks
Large vendor command tables are only partially documented, including comments noting questionable page selection and missing parameters in vendor code. `unprepare()` returns DSI command errors before disabling regulators, so an error could leave supplies on. Variant descriptors share similar physical sizes but different timings, which should be checked when adding another compatible.

## Test/build signals
Build should cover all descriptor symbols and init arrays. Runtime testing should confirm correct compatible selection, regulator ordering, reset polarity, DSI attach, fixed mode publication, backlight hookup, and repeated prepare/unprepare cycles without supply leaks or DSI command failures.
