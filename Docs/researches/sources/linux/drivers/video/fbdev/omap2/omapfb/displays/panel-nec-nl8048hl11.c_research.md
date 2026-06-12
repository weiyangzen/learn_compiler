# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/displays/panel-nec-nl8048hl11.c

## Purpose
This file implements the NEC NL8048HL11 SPI-configured WVGA DPI panel for OMAP2 OMAPFB DSS. It initializes panel registers over SPI, controls reset GPIO, supports basic PM sleep/resume, and delegates pixel output to an upstream DPI source.

## Important APIs/Data Structures
`struct panel_drv_data` embeds an `omap_dss_device`, upstream `in`, video mode, data-line count, reset GPIO, and SPI device. `nec_8048_init_seq` is the panel register initialization table. `nec_8048_panel_timings` defines 800x480 at 23.8 MHz. `nec_8048_ops` provides display callbacks.

## Control Flow
`nec_8048_probe()` requires OF, configures SPI mode 0 with 32-bit words, initializes the panel over SPI, allocates state, finds upstream source, obtains reset GPIO, initializes timings, registers the DPI display, and stores driver data. Enable validates connection, applies data lines/timings, enables upstream DPI, asserts reset GPIO according to legacy polarity expectations, and marks active. Suspend sends register 2 value 1 and waits; resume redoes SPI setup, sends register 2 value 0, and reruns the init sequence.

## Dependencies
The driver depends on SPI, GPIO descriptors, PM sleep infrastructure, and OMAPDSS DPI operations. Kconfig requires SPI and backlight class support for this panel symbol.

## Integration Points
The OF compatible is `omapdss,nec,nl8048hl11`. It registers as a DPI display and forwards timing checks/settings to the upstream DPI source.

## Risks
The SPI initialization sequence runs before state allocation and before reset GPIO acquisition, so hardware sequencing is rigid. `init_nec_8048_wvga_lcd()` ignores individual SPI-send errors and returns 0. Comments note incorrect polarity in existing DTS files, so reset GPIO semantics are legacy-sensitive. Data-line count is not parsed.

## Test/Build Signals
Build is selected by `CONFIG_FB_OMAP2_PANEL_NEC_NL8048HL11`. Runtime signals include successful 32-bit SPI setup, source and reset GPIO acquisition, display registration, correct suspend/resume SPI commands, and visible 800x480 output.
