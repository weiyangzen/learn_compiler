# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/displays/panel-lgphilips-lb035q02.c

## Purpose
This file implements the LG.Philips LB035Q02 SPI-configured DPI LCD panel for OMAP2 OMAPFB DSS. It programs the panel controller over SPI and uses an upstream DPI source for pixel data.

## Important APIs/Data Structures
`lb035q02_timings` defines 320x240 timing at 6.5 MHz with signal polarity fields. `struct panel_drv_data` embeds an `omap_dss_device`, upstream `in`, SPI device, data-line count, video mode, and enable GPIO. `lb035q02_ops` provides display connect/enable/timing callbacks.

## Control Flow
`lb035q02_panel_spi_probe()` requires OF, allocates state, stores the SPI device, gets the required enable GPIO, finds the upstream source, initializes timings, fills `dssdev` as a DPI display, and registers it. `lb035q02_connect()` connects upstream DPI and runs `init_lb035q02_panel()`, which writes the panel init register sequence using two-part SPI messages. Enable applies data lines and timings, enables upstream DPI, asserts enable GPIO, and marks active.

## Dependencies
The driver depends on SPI, GPIO descriptors, OMAPDSS DPI operations, and the OMAPFB DSS display registration API.

## Integration Points
The OF compatible is `omapdss,lgphilips,lb035q02`. It registers as a display sink and is selected by `CONFIG_FB_OMAP2_PANEL_LGPHILIPS_LB035Q02`.

## Risks
SPI register writes do not check individual initialization failures because `init_lb035q02_panel()` ignores return values. The required enable GPIO must be present. `data_lines` is available but not parsed. Panel initialization occurs on connect rather than probe or enable, so reconnect behavior matters.

## Test/Build Signals
Build requires SPI and the panel Kconfig symbol. Runtime signals include successful SPI driver binding, display registration, no SPI transfer errors during init if instrumented, enable GPIO assertion, and correct 320x240 output.
