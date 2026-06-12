# Research: sources/linux/drivers/gpu/drm/panel/panel-sony-tulip-truly-nt35521.c

## Purpose
This file implements a MIPI DSI DRM panel driver for the Sony Tulip Truly NT35521 panel. It programs a long NT35521 page-based initialization sequence, panel power rails, reset, a backlight-enable GPIO, and a DCS brightness backlight device.

## Important APIs/data structures
`struct truly_nt35521` stores the DRM panel, DSI device, two regulators (`positive5`, `negative5`), reset GPIO, and backlight-enable GPIO. `nt35521_switch_page()` wraps the command-page selector. `truly_nt35521_on()` contains the multi-page vendor register program, including gamma, GIP, timing, tear-on, sleep-out, display-on, and control-display setup. Backlight operations use DCS display brightness read/write.

## Control flow
Probe allocates state, obtains regulators and GPIOs, configures four-lane RGB888 video burst DSI with HSE, no EOT, and non-continuous clock, creates a raw backlight, adds the panel, and attaches. `prepare()` enables regulators, toggles reset, and runs the initialization sequence. `enable()` asserts the backlight-enable GPIO. `disable()` deasserts that GPIO. `unprepare()` sends display-off and sleep-in, asserts reset, and disables regulators. `get_modes()` advertises a 720x1280 preferred mode.

## Dependencies
The driver depends on DRM panel/modes, MIPI DSI, MIPI DSI multi-context helpers, DCS command definitions, GPIO, regulator bulk APIs, backlight registration, OF match data, and delay helpers.

## Integration points
The DSI driver matches `sony,tulip-truly-nt35521`. DRM panel callbacks separate panel command power-up from the physical backlight-enable GPIO. The created backlight device uses the DSI device as driver data and exposes 0-255 raw brightness.

## Risks
The initialization table is long, vendor-derived, and largely opaque; register-byte mistakes can affect gamma, GIP routing, or power timing. `truly_nt35521_reset()` sets reset high twice before driving low, which is board/polarity dependent and must match the GPIO active state. On prepare failure after regulators are enabled, reset is asserted but regulators are not disabled in the error path. Backlight brightness commands do not toggle LPM mode, so host mode flags must already be suitable.

## Test/build signals
Build with MIPI DSI, backlight, GPIO, and regulator support. Runtime checks include DSI attach, regulator sequencing, reset polarity, visible 720x1280 output, backlight GPIO behavior, DCS brightness read/write, and clean detach/remove.
