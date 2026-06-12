# Research: sources/linux/drivers/gpu/drm/panel/panel-boe-himax8279d.c

## Purpose
Implements a MIPI DSI DRM panel driver for BOE Himax8279D-based TFT LCD modules, with separate 8-inch and 10-inch initialization command tables.

## Important APIs/data structures
- `struct panel_cmd` stores one command byte and one data byte.
- `struct panel_desc` stores fixed display mode, bpc, dimensions, DSI flags/format/lanes, and pointer/count for the on-command table.
- `struct panel_info` stores DRM panel, DSI link, descriptor, and three GPIOs (`enable`, `pp33`, `pp18`).
- Two descriptor instances select 8-inch or 10-inch command arrays through OF match data.

## Control flow
- Probe allocates a DSI panel, reads descriptor match data, configures DSI mode flags/format/lanes, initializes GPIO/backlight/panel registration through `panel_add()`, and attaches to the DSI host.
- Prepare enables GPIO rails in order, toggles reset through `enable_gpio`, sends descriptor-specific initialization commands, exits sleep, waits, turns display on, and powers off GPIOs on failure.
- Enable waits and sends display-on again.
- Disable sends display-off. Unprepare sends display-off, enters sleep, waits, and disables GPIO rails.
- Get-modes duplicates the shared 1200x1920 mode and fills physical size and bpc from the descriptor.

## Dependencies
Uses Linux GPIO, regulator include coverage, delay, OF, DRM device/DSI/modes/panel APIs, and MIPI display constants. Kconfig requires DSI, OF, and backlight support.

## Integration points
Bound by compatibles `boe,himax8279d8p` and `boe,himax8279d10p`. Optional backlight is acquired from device tree. The DSI host consumes the configured four-lane RGB888 video mode.

## Risks
The `on_cmds_num` fields are manual constants rather than `ARRAY_SIZE()`, so they can drift from command array length. GPIO operations use `gpiod_set_value()` rather than cansleep variants, so GPIO provider constraints matter. Prepare and enable both issue display-on, which may be redundant but hardware-dependent. The `send_mipi_cmds()` `cmds` argument is ignored for count and uses the descriptor count.

## Test/build signals
Build with `CONFIG_DRM_PANEL_BOE_HIMAX8279D`. Runtime validation includes both compatibles selecting correct physical dimensions/command tables, DSI attach, GPIO sequencing, successful command-table transfer, and panel suspend/resume transitions.
