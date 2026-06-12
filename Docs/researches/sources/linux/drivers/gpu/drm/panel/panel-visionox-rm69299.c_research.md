# Research: sources/linux/drivers/gpu/drm/panel/panel-visionox-rm69299.c

## Purpose
This file implements a DRM MIPI-DSI panel driver for Visionox RM69299 panels. It supports two compatible variants through descriptor data: a 1080x2248 60 Hz panel and a "shift" 1080x2160 60 Hz panel. The driver is responsible for regulator and reset sequencing, panel initialization command upload, mode reporting, optional raw backlight control, DSI host attachment, and panel removal.

## Important APIs/Data Structures
The main state object is `struct visionox_rm69299`, which embeds `struct drm_panel` and stores the DSI device, reset GPIO, regulator array, and selected `struct visionox_rm69299_panel_desc`. The descriptor carries the display mode, init command table, command count, and optional brightness limits. Important APIs include `devm_drm_panel_alloc()`, `drm_panel_add()`, `mipi_dsi_attach()`, `mipi_dsi_dcs_write_buffer_multi()`, `mipi_dsi_dcs_exit_sleep_mode_multi()`, `mipi_dsi_dcs_set_display_on_multi()`, `devm_regulator_bulk_get_const()`, and `devm_backlight_device_register()`.

## Control Flow
Probe allocates the panel context, retrieves match data, gets `vdda` and `vdd3p3` regulators, gets the reset GPIO, creates a backlight if the descriptor exposes a nonzero maximum, registers the panel, configures four RGB888 DSI lanes, and attaches to the DSI host. `prepare()` enables regulators, toggles reset with the required timing, switches DSI to low-power mode, writes every two-byte init command, exits sleep, waits, turns the display on, and returns the accumulated DSI error. `unprepare()` clears low-power mode, sends display-off and sleep commands, waits per DCS timing, and disables power. `get_modes()` duplicates the descriptor mode and marks it preferred.

## Dependencies
The file depends on Linux regulator, GPIO, delay, module, property/match-data, backlight, MIPI DSI, DCS, DRM modes, and DRM panel helpers. Runtime behavior also depends on device-tree compatible strings providing one of the descriptor-backed matches and on the board exposing the named supplies and reset GPIO.

## Integration Points
It integrates with the DRM panel bridge/connector flow through `drm_panel_funcs`, with MIPI DSI through `module_mipi_dsi_driver()`, and with backlight core through panel-owned `backlight_ops`. The compatible table maps `"visionox,rm69299-1080p-display"` and `"visionox,rm69299-shift"` to distinct initialization and mode data.

## Risks
The initialization tables are opaque vendor command sequences; an incorrect descriptor or mode pairing can produce a powered but unusable panel. The backlight get/update paths clear `MIPI_DSI_MODE_LPM` and only restore it after successful DCS reads/writes, so errors can leave mode flags changed. The 1080x2248 descriptor has no max brightness and therefore creates no internal backlight. Reset polarity and timing are critical and encoded directly.

## Test/Build Signals
Build coverage requires the panel driver to compile with DRM MIPI DSI, panel, regulator, GPIO, and backlight support. Runtime signals include successful DSI attach, one preferred connector mode, absence of DSI accumulated errors in `prepare()`, working display on/off sequencing, and brightness DCS operations on the shift variant.
