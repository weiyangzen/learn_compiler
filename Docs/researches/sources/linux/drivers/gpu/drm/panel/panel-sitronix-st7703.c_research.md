# Research: sources/linux/drivers/gpu/drm/panel/panel-sitronix-st7703.c

## Purpose
This file implements a MIPI DSI DRM panel driver for panels using Sitronix ST7703 or ST7703-like controller command sets. It supports several handheld/mobile panels by selecting a descriptor that provides mode timing, DSI parameters, and a panel-specific initialization sequence.

## Important APIs/data structures
`struct st7703` stores the DRM panel, device pointer, reset GPIO, `vcc` and `iovcc` regulators, debugfs directory, descriptor pointer, and orientation. `struct st7703_panel_desc` contains the fixed mode, DSI lane count, DSI mode flags, pixel format, and an `init_sequence()` callback. Command constants name ST7703 manufacturer registers. Descriptors cover Rocktech JH057N00900, Xingbangda XBD599, Anbernic RG353V v2, Powkiddy RGB30, Powkiddy RGB10MAX3, and Gameforce Chi panels.

## Control flow
Probe allocates the panel, gets reset GPIO and regulators, reads match data and orientation, configures the DSI device from the descriptor, binds optional backlight, adds the panel, attaches to the DSI host, logs the mode, and creates debugfs. `prepare()` asserts reset, enables `iovcc` then `vcc`, waits for supply stabilization, and deasserts reset. `enable()` runs the descriptor init sequence, exits sleep, waits 120 ms, and turns the display on. `disable()` sends display-off and sleep-in with a 120 ms wait. `unprepare()` asserts reset and disables both supplies.

## Dependencies
The driver depends on DRM panel/modes, MIPI DSI multi-context helpers, media bus format metadata, GPIO, regulators, OF match data, delay helpers, and debugfs.

## Integration points
The DSI host uses `st7703_driver`; DT compatibles select descriptor data. DRM connectors receive a duplicated preferred mode, physical dimensions, RGB888 bus format, and panel orientation. `drm_panel_of_backlight()` integrates a DT-provided backlight. Debugfs exposes `allpixelson`, which sends the all-pixels-on command for a timed diagnostic and then cycles the panel through disable/unprepare/prepare/enable.

## Risks
Initialization sequences are largely vendor-supplied and include undocumented or clone-specific commands, so byte-level changes need hardware validation. Some sequences explicitly exit sleep before initialization, while `st7703_enable()` also exits sleep afterward; this is deliberate for panels that need early wake but makes sequencing panel-specific. The debugfs all-pixels-on path assumes the panel was already on and performs a full panel cycle, so it is diagnostic-only and unsafe for normal control paths. Missing match data is not explicitly checked before dereferencing `ctx->desc`.

## Test/build signals
Build with `CONFIG_DRM_PANEL_SITRONIX_ST7703` and MIPI DSI support. Runtime signals include successful regulator/reset acquisition, DSI attach, log output naming the mode and lane count, correct preferred mode and orientation, successful debugfs creation/removal, and a visible display after the descriptor init sequence. Hardware testing should cover every compatible because timing and command tables differ substantially.
