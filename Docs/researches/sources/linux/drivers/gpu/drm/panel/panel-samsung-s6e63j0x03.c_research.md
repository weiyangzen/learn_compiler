# Research: sources/linux/drivers/gpu/drm/panel/panel-samsung-s6e63j0x03.c

## Purpose
This file implements a MIPI DSI AMOLED panel driver for the Samsung S6E63J0X03 320x320 panel. It provides power sequencing, vendor initialization, fixed square mode reporting, and gamma-table backlight control.

## Important APIs/Data Structures
`struct s6e63j0x03` stores device, DRM panel, backlight, two regulators, and reset GPIO. `gamma_tbl` maps nine gamma steps to MTP command payloads. `default_mode` advertises the 320x320 mode. `s6e63j0x03_funcs` supplies the full panel lifecycle.

## Control Flow
Probe configures one-lane RGB888 DSI with no-HFP/HBP/HSA flags, gets `vdd3` and `vci`, gets reset GPIO, registers a 0-100 backlight, adds the panel, and attaches. `prepare()` enables supplies, resets, unlocks level-2/MTP commands, sets porches, frame frequency, column/page addresses, LTPS timing, TE edge, and exits sleep. `enable()` applies ELVSS, address mode, default display brightness, control display, ACL off, TE on, locks MTP, turns display on, and marks backlight on. `disable()` turns display off, reduces backlight power, enters sleep, and waits.

## Dependencies
The driver uses DRM MIPI DSI, DRM panel/modes, regulator bulk APIs, GPIO descriptors, MIPI DCS helpers, and Linux backlight.

## Integration Points
It binds to `samsung,s6e63j0x03`. The column address starts at `FIRST_COLUMN` 20, so the logical 320x320 frame is offset inside panel memory.

## Risks
Brightness index calculation divides by `MAX_BRIGHTNESS / NUM_GAMMA_STEPS`, which creates coarse buckets and clamps the last bucket. Backlight registration is manual and must be unregistered on failure/removal. Many vendor writes depend on keys being unlocked and relocked correctly.

## Test/Build Signals
Build with DRM_MIPI_DSI and BACKLIGHT. Runtime checks include single-lane attach, 320x320 mode, valid reset/power sequencing, gamma update across brightness buckets, and proper backlight power transitions through prepare/enable/disable/unprepare.
