# Research: sources/linux/drivers/gpu/drm/panel/panel-ilitek-ili9805.c

## Purpose
This file implements a DRM MIPI-DSI panel driver for Ilitek ILI9805-controller panels. It supports GiantPlus GPM1790A0 and Tianma TM041XDHG01 variants through descriptor-selected initialization arrays and modes.

## Important APIs/data structures
`struct ili9805_instr` represents one DCS write buffer plus an optional delay. `struct ili9805_desc` stores the panel name, init array, init length, fixed mode, and physical dimensions. `struct ili9805` stores the DRM panel, DSI device, descriptor, `dvdd`/`avdd` regulators, and reset GPIO.

Panel callbacks are `ili9805_prepare`, `ili9805_unprepare`, and `ili9805_get_modes`. `ili9805_activate` iterates over the descriptor init script using `mipi_dsi_dcs_write_buffer`, exits sleep, and turns the display on.

## Control flow
Probe allocates the panel, stores match data, configures DSI for two RGB888 lanes with video/HSE/sync-pulse/non-continuous/LPM/no-EOT flags, gets `dvdd`, `avdd`, and reset GPIO, enables `prepare_prev_first`, binds an OF backlight, registers the panel, and attaches to the DSI host.

Prepare enables `avdd` then `dvdd`, toggles reset, waits, and activates the descriptor sequence. On activation failure it powers off. Unprepare sends display-off and sleep-in through `ili9805_deactivate`, then pulls reset low and disables both regulators. Mode reporting duplicates the descriptor timing as preferred and sets display dimensions from the mode object.

## Dependencies
The file depends on DRM panel/mode APIs, MIPI DSI helpers, MIPI DCS constants, regulators, GPIO, OF match data, and optional backlight lookup.

## Integration points
OF compatibles `giantplus,gpm1790a0` and `tianma,tm041xdhg01` choose the descriptor. Board data must provide `dvdd`, `avdd`, `reset-gpios`, optional backlight, and a DSI host. The descriptor drives both init commands and the exposed mode.

## Risks
The init arrays are static vendor payloads without semantic validation. `ili9805_unprepare` ignores errors from `ili9805_deactivate`, so sleep/display-off failures are not propagated. Descriptor width/height fields exist but `get_modes` uses dimensions from the mode, which are not set in the listed timing structs. The DSI mode flags are shared by both supported panels.

## Test/build signals
Build should compile with MIPI DSI, DRM panel, regulator, GPIO, and backlight support. Runtime signals include successful DSI attach, descriptor-specific init sequence completion, one preferred 480x480 or 480x768 mode, no display-on/display-off DCS errors, and correct regulator/reset behavior across prepare/unprepare.
