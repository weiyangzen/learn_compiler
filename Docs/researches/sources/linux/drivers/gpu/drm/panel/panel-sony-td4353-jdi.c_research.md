# Research: sources/linux/drivers/gpu/drm/panel/panel-sony-td4353-jdi.c

## Purpose
This file implements a MIPI DSI DRM panel driver for Sony Xperia XZ2/XZ2 Compact JDI TD4353 panels. The supported descriptor currently covers a 60 Hz Tama-family 1080x2160 mode.

## Important APIs/data structures
`struct sony_td4353_jdi` embeds the DRM panel and stores the DSI device, three bulk regulators (`vddio`, `vsp`, `vsn`), separate panel and touch reset GPIOs, and a type enum. The main helpers are `sony_td4353_jdi_on()`, `sony_td4353_jdi_off()`, and `sony_td4353_assert_reset_gpios()`. `sony_td4353_jdi_mode_tama_60hz` defines the fixed preferred mode and physical dimensions.

## Control flow
Probe allocates the panel, reads match data into `type`, gets regulators and both reset GPIOs, configures DSI for four RGB888 lanes with non-continuous clock, binds optional backlight, marks `prepare_prev_first`, adds the panel, and attaches to the host. `prepare()` enables all supplies, waits 100 ms, asserts both reset GPIOs, and runs the DCS on-sequence. The on-sequence enters LPM, sets column/page range, tear scanline and tear-on, address mode, pixel format, partial rows, exits sleep, waits 70 ms, starts memory write, and turns display on. `unprepare()` runs off-sequence, drops both resets, and disables supplies.

## Dependencies
The driver depends on DRM panel/modes, MIPI DSI multi-context helpers, GPIO, regulators, OF match data, delay helpers, and MIPI DCS command definitions.

## Integration points
The DSI driver matches `sony,td4353-jdi-tama`. DRM exposes a single preferred 1080x2160 mode with dimensions from the mode. Backlight is supplied through `drm_panel_of_backlight()`. The touch reset GPIO indicates coordination with touch/display hardware reset wiring.

## Risks
Only one type is implemented; `get_modes()` returns `-EINVAL` for unknown match data. Reset GPIOs are requested as `GPIOD_ASIS`, so the board description must provide correct electrical defaults. Off sequence clears LPM before sending display-off/sleep commands; host behavior must tolerate this. The DCS sequence is short and panel-specific, so missing vendor commands would only be caught on hardware.

## Test/build signals
Build with MIPI DSI and DRM panel enabled. Runtime validation should confirm regulator names, both reset GPIOs, DSI attach, backlight binding, correct 1080x2160 mode, successful sleep-out/display-on, tear behavior, and clean power-down with both reset lines deasserted.
