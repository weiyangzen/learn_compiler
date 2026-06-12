# Research: sources/linux/drivers/gpu/drm/panel/panel-samsung-ld9040.c

## Purpose
This file implements a DRM panel driver for LD9040 AMOLED panels controlled over 9-bit SPI. It uses device-tree-provided video timings, power/reset delays, and panel size, and provides gamma-table based brightness control.

## Important APIs/Data Structures
`struct ld9040` stores the DRM panel, supplies, reset GPIO, timing/dimension properties, brightness index, and an accumulated `error` state. `ld9040_gammas` is a 25-entry gamma table. `ld9040_drm_funcs` implements the panel callbacks, while `ld9040_bl_ops` updates brightness by writing gamma commands.

## Control Flow
Probe allocates the panel, parses the videomode and timing properties, gets `vdd3` and `vci` regulators plus reset GPIO, configures SPI for 9 bits per word, registers a raw non-linear backlight, and adds the panel. `prepare()` powers on, toggles reset using DT delays, then runs `ld9040_init()`. Init unlocks user settings, writes panel/display/power/ELVSS settings, applies current gamma, exits sleep, and turns display on. `unprepare()` waits, sends display-off and sleep-in, clears bus error state, and disables regulators.

## Dependencies
The driver depends on DRM panel/modes, SPI, regulator bulk APIs, GPIO, Linux backlight, and OF videomode parsing.

## Integration Points
It binds to OF compatible `samsung,ld9040` and SPI ID `ld9040`. It exposes a DPI connector and derives its mode from the device tree rather than a built-in fixed mode.

## Risks
The custom 9-bit SPI write path treats the command as a 9-bit word and subsequent bytes as data with bit 8 set; SPI controller incompatibility will break all command writes. Most high-level writes accumulate into `ctx->error`, so callers must clear and inspect that state. Brightness updates can occur while the panel bus is unavailable.

## Test/Build Signals
Build requires SPI, DRM panel, OF videomode, and backlight support. Runtime validation should check successful `spi_setup()` at 9 bits, parsed mode correctness, regulator sequencing, gamma brightness changes across 0-24, and no negative value returned by `ld9040_clear_error()` after prepare.
