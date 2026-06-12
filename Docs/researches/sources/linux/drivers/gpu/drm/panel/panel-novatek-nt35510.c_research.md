# Research: sources/linux/drivers/gpu/drm/panel/panel-novatek-nt35510.c

## Purpose
This file implements a configurable MIPI-DSI DRM panel driver for panels using the Novatek NT35510 controller. It currently supports Hydis HVA40WV1 and Frida FRD400B25025-style configurations with different command/video-mode behavior.

## Important APIs/data structures
`struct nt35510_config` is the core descriptor and contains physical size, fixed mode, DSI mode flags, command feature bits, power/gamma/display-control register values, and timing parameters. `struct nt35510` stores the selected config, panel, device, reset GPIO, regulators, and backlight state. Numerous register macros define manufacturer command pages and packed configuration fields. Backlight support uses `nt35510_bl_ops`.

## Control flow
`nt35510_probe()` allocates the panel, configures two-lane RGB888 DSI rates and descriptor mode flags, gets `vdd`/`vddi` regulators and reset GPIO, attaches an external backlight if present or registers an internal DCS backlight, adds the panel, and attaches DSI. `prepare()` powers on, exits sleep, optionally writes DCS display-control/CABC settings, turns display on, and waits. `power_on()` enables supplies, toggles reset, reads IDs, selects manufacturer pages, and programs power, gamma, and display registers. `unprepare()` turns display off, enters sleep, waits, and powers off.

## Dependencies
The driver depends on DRM panel/mode APIs, MIPI DSI DCS/generic writes, regmap-style bit definitions, bulk regulators, optional reset GPIO, and backlight core.

## Integration points
It binds to `frida,frd400b25025` and `hydis,hva40wv1` and registers as `panel-novatek-nt35510`. It supports command-mode and video-mode configurations through per-panel `mode_flags` and descriptor commands.

## Risks
The descriptor is large and tightly coupled to NT35510 application-note semantics; incorrect tuple lengths or gamma ordering can misprogram power rails or image curves. DSI LP/HS rates are hard-coded despite comments noting panel variance. Internal backlight fallback changes behavior depending on DT backlight presence.

## Test/build signals
Signals include successful regulator voltage setup, reset timing, ID reads, manufacturer page writes, external or internal backlight registration, correct fixed mode, and both command-mode and video-mode panel variants cycling through prepare/unprepare without DSI errors.
