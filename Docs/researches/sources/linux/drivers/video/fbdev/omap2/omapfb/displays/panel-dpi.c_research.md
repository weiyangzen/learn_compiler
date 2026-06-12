# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/displays/panel-dpi.c

## Purpose
This file implements a generic device-tree-described DPI panel for the OMAP2 OMAPFB DSS stack. It reads display timing from DT, connects to an upstream DPI source, and optionally toggles an enable GPIO.

## Important APIs/Data Structures
`struct panel_drv_data` embeds an `omap_dss_device`, upstream `in` device, data-line count, `omap_video_timings videomode`, and optional `enable_gpio`. `panel_dpi_ops` provides display callbacks for connect, disconnect, enable, disable, timings, and resolution.

## Control Flow
`panel_dpi_probe()` requires OF, allocates state, calls `panel_dpi_probe_of()` to get the optional enable GPIO, parse `panel-timing`, convert it to OMAP timings, and find the upstream source. It then fills `dssdev` as `OMAP_DISPLAY_TYPE_DPI` and registers the display. Enable checks connection/state, sets data lines if nonzero, applies timings, enables upstream DPI, asserts the panel GPIO, and marks active. Remove unregisters, disables, disconnects, and releases the source reference.

## Dependencies
The driver depends on GPIO descriptors, OF display timing helpers, OMAPDSS DPI operations, and platform-driver infrastructure.

## Integration Points
The OF compatible is `omapdss,panel-dpi`. It is a sink display in the OMAPDSS graph and delegates pixel-stream generation to the upstream DPI source.

## Risks
`data_lines` is present but not parsed, so it remains zero in this code. The enable GPIO is optional but `gpiod_set_value_cansleep()` is called unconditionally with the descriptor field; this relies on GPIO helper null tolerance. The panel has no regulator or reset sequencing beyond the enable GPIO.

## Test/Build Signals
Build is selected by `CONFIG_FB_OMAP2_PANEL_DPI`. Runtime signals include successful `panel-timing` parsing, source lookup, display registration, and visible output after connect/enable.
