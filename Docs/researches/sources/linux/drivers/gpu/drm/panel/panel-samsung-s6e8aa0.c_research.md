# Research: sources/linux/drivers/gpu/drm/panel/panel-samsung-s6e8aa0.c

## Purpose
This file implements a MIPI DSI DRM panel driver for Samsung S6E8AA0 AMOLED panels. It handles several display versions through ID-detected gamma table variants, DT-provided video timing, optional flips, and complex vendor initialization.

## Important APIs/Data Structures
`struct s6e8aa0_variant` maps display version IDs to gamma tables. `struct s6e8aa0` stores device, panel, supplies, reset GPIO, DT timing/dimensions/delays, brightness, variant/version/id, flip flags, and accumulated error state. Large tables provide gamma payloads for versions 32, 96, and 142/210. `s6e8aa0_drm_funcs` implements the panel lifecycle.

## Control Flow
Probe configures four-lane RGB888 video burst auto-vertical DSI, parses DT videomode/delays/size/flip flags, gets `vdd3` and `vci`, gets reset GPIO, sets default brightness to the brightest gamma index, adds the panel, and attaches. `prepare()` powers on, sets maximum return packet size, reads MTP ID, selects the variant, unlocks command levels, exits sleep, sends panel/display/source/pentile/ELVSS/power setup, applies brightness/gamma, waits `init_delay`, and turns display on. `unprepare()` sends sleep-in and display-off, clears accumulated errors, and powers off.

## Dependencies
The driver depends on DRM MIPI DSI, DRM panel/modes, OF videomode parsing, regulator bulk APIs, GPIO descriptors, and MIPI DCS command helpers.

## Integration Points
It binds to `samsung,s6e8aa0`. Unlike many sibling drivers, mode timing comes from device tree, not a built-in fixed mode. Flip properties influence panel condition setup.

## Risks
Unsupported MTP version IDs abort initialization. The error accumulator means one failed DCS write suppresses later writes until cleared. DT timing and delays are required for correct mode creation and power sequencing. There is no exposed backlight device despite internal brightness/gamma logic.

## Test/Build Signals
Build with DRM_MIPI_DSI and OF videomode support. Runtime validation should check MTP ID read, variant selection for versions 32/96/142/210, DT mode parsing, init-delay behavior, flip properties, and successful gamma update before display-on.
