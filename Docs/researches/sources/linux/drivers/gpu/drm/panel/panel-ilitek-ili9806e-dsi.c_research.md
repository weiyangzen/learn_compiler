# Research: sources/linux/drivers/gpu/drm/panel/panel-ilitek-ili9806e-dsi.c

## Purpose
This file implements the MIPI-DSI transport driver for Ilitek ILI9806E panels using the shared ILI9806E core. It supports Densitron DMT028VGHMCMI-1D and Ortustech COM35H3P70ULC panels with distinct command sequences and fixed modes.

## Important APIs/data structures
`struct ili9806e_dsi_panel_desc` stores the fixed display mode, DSI mode flags, pixel format, lane count, and optional init callback. `struct ili9806e_dsi_panel` stores the DSI device, matched descriptor, and parsed orientation.

Panel callbacks are `ili9806e_dsi_prepare`, `ili9806e_dsi_unprepare`, `ili9806e_dsi_get_modes`, and `ili9806e_dsi_get_orientation`. The transport recovers its state from the shared core through `ili9806e_get_transport`.

## Control flow
Probe allocates the DSI transport state, reads match data, stores driver data, applies descriptor DSI flags/format/lanes, parses panel orientation, calls `ili9806e_probe` with DSI callbacks and connector type, then attaches to the DSI host. On attach failure it removes the core panel.

Prepare calls `ili9806e_power_on`, runs the descriptor init sequence if present, exits sleep, waits 120 ms, and turns display on. Unprepare sends display-off and sleep-in, waits 120 ms, then calls `ili9806e_power_off`. Mode reporting delegates to `drm_connector_helper_get_modes_fixed`.

## Dependencies
The file depends on the shared ILI9806E core header, DRM MIPI DSI helpers, DRM panel/probe helpers, OF/device match data, orientation parsing, and MIPI display constants.

## Integration points
Compatibles `densitron,dmt028vghmcmi-1d` and `ortustech,com35h3p70ulc` select DSI descriptors. The shared core supplies regulator/reset/backlight handling, including its compatible-specific optional `vccio` behavior. The DSI host consumes two RGB888 lanes and descriptor-specific video flags.

## Risks
The command sequences are fixed for the exact panels and include many page-switch writes. Orientation parsing failure aborts probe. `ili9806e_dsi_remove` does not report detach errors. The core's compatible-specific supply behavior means adding a new DSI descriptor may also require a core change if it needs more than `vdd`.

## Test/build signals
Build should link against `panel-ilitek-ili9806e-core` exports and DRM MIPI DSI helpers. Runtime signals include successful orientation parsing, core probe, DSI attach, one fixed mode per compatible, panel init without accumulated DSI errors, and clean display-off/sleep/power-off on unprepare.
