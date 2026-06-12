# Research: sources/linux/drivers/gpu/drm/panel/panel-samsung-s6e63m0.c

## Purpose
This file is the shared Samsung S6E63M0 AMOLED panel core used by both DSI and SPI/DBI transport wrappers. It implements panel registration, power/reset, initialization, LCD type detection, fixed mode reporting, and gamma/ACL/ELVSS backlight control.

## Important APIs/Data Structures
`struct s6e63m0` stores device state, transport data, transport callbacks, DRM panel, backlight, detected LCD type, ELVSS pulse, DSI-vs-DPI mode, supplies, reset GPIO, and accumulated error state. Large static tables define gamma 2.2 curves, ACL payloads, ACL-per-gamma mapping, ELVSS offsets, and ELVSS-per-gamma mapping. `s6e63m0_probe()` and `s6e63m0_remove()` are exported for wrappers.

## Control Flow
Transport wrappers call `s6e63m0_probe()` with read/write callbacks and `dsi_mode`. The core gets optional `max-brightness`, regulators, reset GPIO, initializes a DRM panel as DSI or DPI, registers backlight, and adds the panel. `prepare()` powers on, unlocks level-2 and MTP keys, reads ID bytes, chooses ELVSS defaults, and sends panel condition/gamma/source/pentile/BC/temperature/ELVSS initialization. `enable()` exits sleep, turns display on, writes error-check settings, and enables backlight. `disable()` disables backlight, sends display-off and sleep-in. `set_brightness()` updates ELVSS, ACL, gamma, then commits gamma.

## Dependencies
The core depends on DRM panel/modes, media bus formats, regulator and GPIO APIs, Linux backlight, and the transport callbacks supplied by the DSI/SPI files.

## Integration Points
It is not a bus driver by itself. `panel-samsung-s6e63m0-dsi.c` and `panel-samsung-s6e63m0-spi.c` bind devices and delegate here. The `dsi_mode` flag changes connector type and panel condition command bytes.

## Risks
All bus failures funnel into `ctx->error`; missed clearing or ignored errors can hide partial initialization. Backlight brightness indexes directly into arrays sized by `MAX_BRIGHTNESS`, so property clamping is important. LCD ID detection changes ELVSS behavior and falls back to a default pulse for unknown panels.

## Test/Build Signals
Build should include the core and at least one transport wrapper. Runtime checks include MTP ID logging, correct connector type, fixed 480x800 mode with RGB888 bus format, backlight max-brightness clamping, and successful gamma/ACL/ELVSS writes across the configured brightness range.
