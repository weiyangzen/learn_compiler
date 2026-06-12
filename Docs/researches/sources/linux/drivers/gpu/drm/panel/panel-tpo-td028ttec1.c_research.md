# Research: sources/linux/drivers/gpu/drm/panel/panel-tpo-td028ttec1.c

## Purpose
This file implements a SPI-controlled DPI DRM panel driver for the Toppoly TD028TTEC1 panel. It programs a JBT6K74-like controller over 9-bit SPI and exposes a fixed 480x640 DPI mode.

## Important APIs/data structures
`struct td028ttec1_panel` embeds the DRM panel and stores the SPI device. Register constants define sleep, display, power, gamma, booster, timing, and output-control commands. Helpers `jbt_ret_write_0()`, `jbt_reg_write_1()`, and `jbt_reg_write_2()` send command-only, one-byte, and two-byte register writes while propagating an optional accumulated error.

## Control flow
Probe allocates the panel, sets SPI mode 3 and 9-bit words, sets up SPI, binds an OF backlight, and adds the panel. `prepare()` sends three command-zero wake pulses, exits deep standby, configures RGB interface, power, output control, sleep-out, display mode, pixel format, booster/power voltages, gamma, clock, blanking, and timing registers. `enable()` sends display-on. `disable()` sends display-off. `unprepare()` programs output control, sleep-in, and power-off. `get_modes()` duplicates the fixed mode and sets DPI bus flags.

## Dependencies
The driver depends on SPI, DRM panel/modes/connector bus flags, MIPI DCS-like register definitions, delay helpers, OF and SPI match tables, and optional panel backlight binding.

## Integration points
The SPI driver matches `tpo,td028ttec1` and legacy `toppoly,td028ttec1`. DRM exposes a DPI connector mode and bus flags suitable for older OMAP/OpenMoko-style boards. Backlight comes from `drm_panel_of_backlight()`.

## Risks
The bus-flag comment notes uncertainty about sync sampling edge and asks for real-device testing. Disable and unprepare ignore write failures by passing NULL error accumulators. The prepare sequence is historical and register-heavy; changing values without hardware and datasheet confirmation is risky. Remove calls `drm_panel_remove()`, then disables/unprepares the panel, which is a different order than many newer drivers.

## Test/build signals
Build with SPI and DRM panel support. Runtime validation should include 9-bit SPI setup, successful register programming, visible 480x640 mode, correct DPI sampling edge on hardware, backlight binding, and clean remove behavior.
