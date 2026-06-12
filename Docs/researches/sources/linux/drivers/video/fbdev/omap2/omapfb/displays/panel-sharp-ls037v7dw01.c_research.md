# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/displays/panel-sharp-ls037v7dw01.c

## Purpose
This file implements the Sharp LS037V7DW01 DPI LCD panel for OMAP2 OMAPFB DSS. It controls panel regulator and GPIO sequencing while using an upstream DPI source for display data.

## Important APIs/Data Structures
`struct panel_drv_data` embeds an `omap_dss_device`, upstream `in`, regulator `vcc`, data-line count, video timings, and GPIOs for reset (`resb`), power/init (`ini`), mode (`mo`), horizontal scan (`lr`), and vertical scan (`ud`). `sharp_ls_timings` defines 480x640 timing at 19.2 MHz. `sharp_ls_ops` provides display callbacks.

## Control Flow
`sharp_ls_probe()` requires OF, allocates state, calls `sharp_ls_probe_of()` to get the `envdd` regulator, required GPIOs, and upstream source, initializes timings, fills a DPI display, and registers it. Enable applies data lines/timings, enables the regulator, enables upstream DPI, waits 50 ms, deasserts reset and asserts INI, then marks active. Disable deasserts INI and reset, waits 100 ms, disables upstream DPI, disables the regulator, and marks disabled.

## Dependencies
The driver depends on regulator consumers, GPIO descriptors, OF/platform support, and OMAPDSS DPI operations. Kconfig requires backlight class support and excludes the equivalent DRM panel driver.

## Integration Points
The OF compatible is `omapdss,sharp,ls037v7dw01`. It registers as a DPI display in the OMAPDSS graph and forwards timing operations to the upstream DPI source.

## Risks
All GPIOs are required by probe, so DTS omissions fail binding. `sharp_ls_get_gpio_of()` ignores its `val` argument, so initial high/low intent in the caller comments is not implemented. On upstream DPI enable failure, `regulator_disable(ddata->vcc)` is called even if `vcc` is null; the local path only reaches that after a successful optional check, but null handling should be verified. Data-line count is present but not parsed.

## Test/Build Signals
Build is selected by `CONFIG_FB_OMAP2_PANEL_SHARP_LS037V7DW01`. Runtime signals include regulator/GPIO acquisition, source lookup, display registration, ordered enable/disable delays, and correct 480x640 output.
