# Research: sources/linux/drivers/gpu/drm/panel/panel-khadas-ts050.c

## Purpose
This file implements a DRM panel driver for Khadas TS050 MIPI-DSI displays. It supports two compatible variants, `khadas,ts050` and `khadas,ts050v2`, that share one 1080x1920 timing model but use different vendor-provided initialization command tables.

## Important APIs/data structures
The central state is `struct khadas_ts050_panel`, embedding `struct drm_panel` and storing the DSI link, power regulator, reset/enable GPIOs, and selected `struct khadas_ts050_panel_data`. Init commands are represented by `struct khadas_ts050_panel_cmd` with a command byte, up to 55 data bytes, and a payload size. The DRM callbacks are in `khadas_ts050_panel_funcs`, and compatible-to-data routing is handled by `khadas_ts050_of_match`.

## Control flow
`khadas_ts050_panel_probe()` selects match data, programs DSI lanes/format/mode flags, allocates the panel, acquires resources through `khadas_ts050_panel_add()`, then attaches to the DSI host. `prepare()` powers the panel, toggles enable/reset lines, writes undocumented page-selection setup, streams the chosen init table, exits sleep, enables TE, and turns display on. `disable()` sends display-off. `unprepare()` enters sleep, deasserts GPIOs, and disables the regulator. `get_modes()` duplicates the single fixed mode and fills display size and 8 bpc.

## Dependencies
The driver depends on DRM panel/core mode helpers, MIPI DSI DCS helpers, a `"power"` regulator, required `"reset"` and `"enable"` GPIOs, and optional DT backlight via `drm_panel_of_backlight()`.

## Integration points
It registers as a `mipi_dsi_driver` named `panel-khadas-ts050`. Device tree selects the init sequence through compatible data. The panel exposes `DRM_MODE_CONNECTOR_DSI` and expects a four-lane RGB888 video-burst DSI host with LPM and no EoT packet flags.

## Risks
Most command sequences are undocumented vendor payloads, so changes can regress panel bring-up without compiler-visible errors. Error cleanup in `prepare()` disables power and asserts reset, but DCS writes before the init loop are not checked. Both panel variants share timing and physical size, which may be wrong if future variants diverge.

## Test/build signals
Build coverage requires the DRM panel and MIPI DSI configs that compile this source. Runtime validation should confirm probe, DSI attach, reset polarity, regulator sequencing, backlight discovery, `prepare`/`disable`/`unprepare` cycling, and a stable 1080x1920 image with TE enabled.
