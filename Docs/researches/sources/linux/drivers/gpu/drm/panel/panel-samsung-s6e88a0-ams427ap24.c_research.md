# Research: sources/linux/drivers/gpu/drm/panel/panel-samsung-s6e88a0-ams427ap24.c

## Purpose
This file implements a DSI DRM panel driver for the Samsung AMS427AP24 panel with an S6E88A0 controller. It includes detailed brightness-to-candela mapping, AID/ELVSS/gamma table programming, optional horizontal flip, and fixed 540x960 timing.

## Important APIs/Data Structures
`struct s6e88a0_ams427ap24` stores DRM panel, backlight, DSI device, supplies, reset GPIO, and `flip_horizontal`. Tables map 0-255 brightness to 54 candela steps, 39 AID entries, 17 ELVSS entries, and 54 gamma payloads. `s6e88a0_ams427ap24_panel_funcs` supplies prepare/unprepare/get_modes, while backlight ops call the table-driven brightness setter.

## Control Flow
Probe gets `vdd3` and `vci` supplies, reset GPIO, sets two-lane RGB888 video burst/no-EOT/no-HFP DSI, reads `flip-horizontal`, registers backlight, adds panel, and attaches. `prepare()` enables supplies, resets, runs keyed vendor setup, exits sleep, optionally writes the flip command, applies current brightness, and turns display on. `set_brightness()` maps brightness to candela, selects AID/ELVSS/gamma payloads, writes them under level-1 key, and commits gamma. `unprepare()` sends display-off/sleep-in, resets, and disables supplies.

## Dependencies
The driver depends on DRM DSI and fixed-mode helpers, Linux backlight, regulator bulk APIs, GPIO, device property APIs, and MIPI DCS multi-context helpers.

## Integration Points
It binds to `samsung,s6e88a0-ams427ap24` as `panel-s6e88a0-ams427ap24`. The backlight is internal and defaults to brightness 180 of 255.

## Risks
Brightness mapping has multiple table index regimes; off-by-one errors can select invalid AID or ELVSS entries. The vendor command sequence uses key levels and opaque payloads. Horizontal flip is controlled by a device property and affects display orientation during init.

## Test/Build Signals
Build with DRM_MIPI_DSI and BACKLIGHT. Runtime tests should cover brightness at 0, threshold values, and 255, horizontal flip property behavior, fixed 540x960 mode, DSI attach, and no accumulated errors when applying AID/ELVSS/gamma tables.
