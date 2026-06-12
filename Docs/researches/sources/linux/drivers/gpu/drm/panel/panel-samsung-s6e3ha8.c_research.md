# Research: sources/linux/drivers/gpu/drm/panel/panel-samsung-s6e3ha8.c

## Purpose
This file implements a MIPI DSI DRM panel driver for the Samsung S6E3HA8 WQHD AMOLED panel. The panel requires Display Stream Compression (DSC), vendor keyed initialization, fixed 1440x2960 timing, and regulator/reset sequencing.

## Important APIs/Data Structures
`struct s6e3ha8` holds the DRM panel, DSI device, `drm_dsc_config`, reset GPIO, and supplies. `s6e3ha8_supplies` names `vdd3`, `vci`, and `vddr`. Macros wrap level 1/2/3 test-key commands and AFC disable. `s6e3ha8_amb577px01_wqhd_panel_funcs` implements the lifecycle.

## Control Flow
Probe gets regulators and reset GPIO, configures four-lane RGB888 DSI with noncontinuous/no-HFP/HBP/HSA/no-EOT flags, adds the panel, assigns `dsi->dsc`, fills DSC version/slice/bpp fields, and attaches. `prepare()` enables supplies, waits, resets, runs vendor init with compression mode enabled, packs a PPS with `drm_dsc_pps_payload_pack()`, sends the PPS under a key, waits 28 ms, and returns accumulated DSI status. `enable()` sends display-on. `disable()` sends display-off, disables AFC, and waits 160 ms. `unprepare()` disables supplies.

## Dependencies
The file depends on DRM DSI, DRM DSC helpers, DRM fixed-mode helper, regulator bulk APIs, GPIO descriptors, and MIPI DSI multi-context commands.

## Integration Points
It binds to `samsung,s6e3ha8` and registers as `panel-s6e3ha8`. It unconditionally enables DSI DSC by assigning `dsi->dsc`, so the host must support DSC and PPS transfer.

## Risks
DSC parameters are hard-coded for 1440 width with two 720-pixel slices; incompatible host DSC capabilities will fail or produce bad output. No backlight is registered. The reset sequence toggles high-low-high, unlike many active-low reset panels, so GPIO polarity is important.

## Test/Build Signals
Build with DRM_DSC and DRM_MIPI_DSI. Runtime validation should confirm `dsi->dsc` negotiation, PPS command success, fixed 1440x2960 mode, regulator sequencing, and no blank output after compression mode and display-on.
