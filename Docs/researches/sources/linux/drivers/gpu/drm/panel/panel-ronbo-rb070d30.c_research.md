# Research: sources/linux/drivers/gpu/drm/panel/panel-ronbo-rb070d30.c

## Purpose
This file implements a DRM panel driver for the Ronbo RB070D30 1024x600 MIPI DSI panel. It exposes a fixed display mode, controls panel power sequencing through one regulator and several GPIOs, and attaches the panel to a four-lane RGB888 DSI host.

## Important APIs/Data Structures
`struct rb070d30_panel` stores the `drm_panel`, DSI device, `vcc-lcd` regulator, and `power`, `reset`, `updn`, and `shlr` GPIOs. `default_mode` describes the 1024x600 timing, physical size, and pixel clock. The `rb070d30_panel_funcs` table wires `get_modes`, `prepare`, `enable`, `disable`, and `unprepare` into DRM.

## Control Flow
Probe allocates the panel with `devm_drm_panel_alloc()`, acquires regulator/GPIO resources, configures external backlight from device tree, registers the panel, sets DSI mode flags, and attaches. `prepare()` enables power, asserts the power GPIO, then releases reset with fixed 20 ms gaps. `enable()` sends DCS sleep-out; `disable()` sends sleep-in. `unprepare()` asserts reset, drops the power GPIO, and disables the regulator.

## Dependencies
The driver depends on DRM panel helpers, MIPI DSI DCS helpers, regulator and GPIO consumer APIs, media bus format definitions, and optional DT-provided backlight binding via `drm_panel_of_backlight()`.

## Integration Points
It binds to `ronbo,rb070d30`, registers as `panel-ronbo-rb070d30`, and reports `MEDIA_BUS_FMT_RGB888_1X24`, 8 bpc, and DSI connector type. It expects device tree supplies and GPIO names matching the probe lookups.

## Risks
The GPIO sequencing is hard-coded and assumes active-high logical values. `updn` and `shlr` are forced low only during probe, so board polarity errors can silently flip scan direction. The DCS sleep commands are returned directly, so host command failures affect panel lifecycle.

## Test/Build Signals
Build coverage should include this driver with DRM panel and MIPI DSI enabled. Runtime signals are successful regulator/GPIO acquisition, `mipi_dsi_attach()` success, one fixed mode appearing on the connector, and absence of sleep-in/sleep-out DSI errors.
