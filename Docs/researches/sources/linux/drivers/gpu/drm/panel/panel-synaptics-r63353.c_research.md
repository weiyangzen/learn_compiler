# Research: sources/linux/drivers/gpu/drm/panel/panel-synaptics-r63353.c

## Purpose
This file implements a MIPI DSI DRM panel driver for panels using a Synaptics R63353 controller, currently represented by the Sharp LS068B3SX02 panel. It handles analog/digital power sequencing, reset, a small initialization command list, fixed mode reporting, and shutdown cleanup.

## Important APIs/data structures
`struct r63353_instr` stores one initialization byte sequence. `struct r63353_desc` describes a panel name, init table, mode, and physical dimensions. `struct r63353_panel` stores the DRM panel, DSI device, reset GPIO, `dvdd` and `avdd` regulators, and descriptor. The Sharp descriptor defines a 640x1280 mode and a short init table for brightness/control/CABC-like registers plus display-on.

## Control flow
Probe allocates the panel, obtains match data, configures DSI as two-lane RGB888 video sync pulse mode with non-continuous clock, LPM, and no EOT, gets regulators and reset GPIO, binds optional backlight, adds the panel, and attaches. `prepare()` enables `avdd`, waits, enables `dvdd`, waits, releases reset, then calls `r63353_panel_activate()`. Activation soft-resets, waits, enters sleep, sends each init command, waits, exits sleep, waits, and turns display on. `unprepare()` sends display-off/sleep-in and powers off. Shutdown calls `drm_panel_unprepare()`.

## Dependencies
The driver depends on DRM panel/modes, MIPI DSI multi-context helpers, media bus format metadata, GPIO, regulators, OF match data, delay helpers, and MIPI DCS definitions.

## Integration points
The OF compatible `sharp,ls068b3sx02` selects the Sharp descriptor. DRM connectors receive the fixed preferred mode, physical dimensions, and RGB888 1x24 bus format. Backlight binding uses `drm_panel_of_backlight()`.

## Risks
`r63353_panel_activate()` enters sleep before sending the descriptor init table, which is intentional here but unusual and panel-specific. If activation fails, reset is driven low and power is disabled, but command-level diagnostics are limited to accumulated error. The descriptor pointer is cast from match data and assumed non-null. The power-on delay before reset release is long, so attempts to optimize boot time could destabilize the panel.

## Test/build signals
Build with MIPI DSI, regulator, GPIO, and DRM panel support. Runtime validation should confirm the two supply sequence, reset timing, DSI mode flags, fixed 640x1280 mode, RGB888 bus format, successful prepare/unprepare, and shutdown unprepare behavior.
