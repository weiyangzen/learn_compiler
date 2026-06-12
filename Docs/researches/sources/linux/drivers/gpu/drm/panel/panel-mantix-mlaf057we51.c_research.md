# Research: sources/linux/drivers/gpu/drm/panel/panel-mantix-mlaf057we51.c

## Purpose
This file implements a DRM MIPI-DSI driver for Mantix MLAF057WE51-X and YS YS57PSS36BH5GQ panels. The variants share power and command sequencing while using different fixed timings.

## Important APIs/data structures
`struct mantix` stores the device, DRM panel, reset GPIO, touch-panel reset GPIO, three regulators (`avdd`, `avee`, `vddi`), and selected default mode. `mantix_init_sequence()` sends a short vendor command sequence. `mantix_of_match` maps compatibles to `default_mode_mantix` or `default_mode_ys`. A single RGB888 media bus format is advertised.

## Control flow
`mantix_probe()` allocates the panel, selects match data, gets GPIOs and regulators, configures four-lane RGB888 video burst/sync-pulse/LPM DSI, attaches backlight, adds the panel, and attaches to DSI. `prepare()` enables `vddi`, `avdd`, then `avee` with documented delays, deasserts touch and panel resets, and waits. `enable()` sends init commands, waits, exits sleep, waits 120 ms, and sends display-on. `disable()` sends display-off and sleep-in. `unprepare()` disables supplies in reverse-ish order and asserts GPIOs.

## Dependencies
Dependencies include DRM panel/mode APIs, MIPI DSI multi-context helpers, media bus format definitions, required reset and touch-reset GPIOs, required regulators, and optional DT backlight.

## Integration points
The driver registers as `panel-mantix-mlaf057we51` and binds to two compatible strings. It reports connector size, mode, and RGB888 bus format through `get_modes()`.

## Risks
`prepare()` does not unwind already-enabled regulators if enabling a later supply fails. Vendor commands are minimally documented. Touch reset is controlled by the panel driver, so board designs sharing that GPIO must match this sequencing.

## Test/build signals
Build should cover both compatible entries. Runtime validation should check regulator ordering, reset and touch-reset polarity, DSI host attach, mode selection by compatible, backlight timing after display-on, and dev_info reporting expected resolution, refresh, bpp, and lane count.
