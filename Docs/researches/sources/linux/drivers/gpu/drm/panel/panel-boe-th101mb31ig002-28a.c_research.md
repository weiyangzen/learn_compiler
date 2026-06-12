# Research: sources/linux/drivers/gpu/drm/panel/panel-boe-th101mb31ig002-28a.c

## Purpose
Implements a MIPI DSI DRM panel driver for BOE TH101MB31IG002-28A and Starry ER88577 800x1280 panels, with descriptor-specific initialization and timing delays.

## Important APIs/data structures
- `struct panel_desc` stores fixed mode, DSI mode flags/format/lanes, init callback, LP11/reset timing options, backlight/display-off delay, sleep/reset delay, and power-off delay.
- `struct boe_th101mb31ig002` stores DRM panel, DSI device, descriptor, power regulator, enable/reset GPIOs, and panel orientation.
- Two init functions, `boe_th101mb31ig002_enable()` and `starry_er88577_init_cmd()`, encode vendor command sequences.
- DRM panel callbacks include prepare, unprepare, disable, get-modes, and get-orientation.

## Control flow
- Probe allocates the DSI panel, stores descriptor match data, configures DSI lanes/format/mode flags, gets power regulator and GPIOs, reads panel orientation from DT, binds backlight, registers the panel, and attaches to DSI host.
- Prepare enables power, optionally waits before LP11, optionally sends a DSI NOP to enter LP11 before reset, waits again, enables the panel GPIO, resets the panel, then calls descriptor-specific init.
- Disable optionally waits for backlight-off delay, sends display-off, waits, enters sleep, and applies descriptor-specific sleep-to-reset delay.
- Unprepare asserts reset, clears enable, disables power, and applies descriptor-specific power-off delay.
- Get-modes sets bpc and connector orientation, then returns the descriptor fixed mode.

## Dependencies
Uses Linux regulator, GPIO, delay, OF/device matching, DRM connector, DSI, panel, modes, and probe-helper APIs.

## Integration points
Bound by compatibles `boe,th101mb31ig002-28a` and `starry,er88577`. Integrates with MIPI DSI host, backlight phandle, and connector orientation handling.

## Risks
Prepare does not unwind regulator/GPIO state if LP11 NOP or init callback fails. Optional reset GPIO is later used unconditionally in reset/unprepare, so device trees without reset need careful validation of GPIO helper tolerance. Descriptor delays are essential to hardware behavior and easy to regress. Orientation is mandatory; missing DT orientation causes probe failure.

## Test/build signals
Build with `CONFIG_DRM_PANEL_BOE_TH101MB31UIG002_28A`. Runtime tests should cover both compatibles, orientation reporting, LP11-before-reset behavior for Starry, backlight sequencing delays, DSI attach, and error handling during init command failure.
