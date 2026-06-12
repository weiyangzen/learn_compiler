# Research: sources/linux/drivers/gpu/drm/panel/panel-himax-hx83102.c

## Purpose
This file implements a DRM MIPI-DSI panel driver for Himax HX83102-family panels. It supports several compatible panels through descriptor-selected mode tables and panel-specific initialization sequences, including BOE, CSOT, IVO, Kingdisplay, Starry, and Holitech variants.

## Important APIs/data structures
`struct hx83102` is the runtime panel object containing the `drm_panel`, DSI device, matched descriptor, orientation, three regulators (`pp1800`, `avdd`, `avee`), and an enable GPIO. `struct hx83102_panel_desc` binds a single fixed display mode, physical size, optional DCS backlight support, and an init callback.

The main DRM callbacks are `hx83102_prepare`, `hx83102_enable`, `hx83102_disable`, `hx83102_unprepare`, `hx83102_get_modes`, and `hx83102_get_orientation`. Brightness support is handled by `hx83102_bl_update_status` and `hx83102_bl_get_brightness` via large DCS brightness commands when the descriptor requests a fallback DCS backlight.

## Control flow
`hx83102_probe` allocates the panel, reads match data, sets four RGB888 DSI lanes with video sync-pulse and low-power flags, then calls `hx83102_panel_add`. Panel add obtains regulators and GPIOs, parses orientation, binds a DT backlight or optional DCS backlight, and registers the panel. Probe then attaches to the DSI host.

Prepare drives the enable GPIO low, enables `pp1800`, `avdd`, and `avee` in order, sends a DSI NOP, toggles the enable GPIO reset pattern, runs the descriptor init sequence, exits sleep, waits, and turns the display on. Disable sends display-off and sleep-in, while unprepare drops enable and disables rails in reverse-ish order. Mode reporting duplicates the descriptor mode and fills width, height, and 8 bpc.

## Dependencies
The driver depends on DRM panel and connector helpers, MIPI DSI helpers, GPIO consumer APIs, regulators, backlight APIs, OF match data, and standard DCS commands from `video/mipi_display.h`.

## Integration points
Device tree compatibles in `hx83102_of_match` select the exact descriptor and init sequence. The DSI host consumes `dsi->lanes`, `dsi->format`, and `dsi->mode_flags`; display pipelines consume the registered `drm_panel`; board files provide `avdd`, `avee`, `pp1800`, `enable-gpios`, optional backlight, and panel orientation.

## Risks
Most behavior is encoded in long vendor command tables, so a wrong compatible or timing value can produce blank panels without compile-time signals. Power sequencing has several sleep windows and regulator rollback paths that must stay aligned with panel electrical needs. DCS backlight operations temporarily clear `MIPI_DSI_MODE_LPM`; failures before restoring mode flags could affect later transfers. `ctx->desc` is assumed valid from OF match data.

## Test/build signals
Useful build signal is successful compilation of the `panel-himax-hx83102` MIPI DSI driver with DRM panel, DSI, regulator, GPIO, and backlight dependencies enabled. Runtime signals include successful DSI attach, no regulator/GPIO probe errors, one preferred mode advertised per compatible, correct orientation reporting, display-on after prepare, and brightness reads/writes on the Holitech DCS-backlight path.
