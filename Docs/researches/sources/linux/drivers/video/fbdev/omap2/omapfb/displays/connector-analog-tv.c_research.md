# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/displays/connector-analog-tv.c

## Purpose
This file implements a generic analog TV connector display for the OMAP2 OMAPFB DSS stack. It wraps an upstream ATV/VENC output and exposes it as a registered display with default PAL-like timings.

## Important APIs/Data Structures
`struct panel_drv_data` embeds an `omap_dss_device`, stores the upstream `in` device, local device pointer, current timings, and an invert-polarity flag. `tvc_pal_timings` defines 720x574 interlaced timing at 13.5 MHz. `tvc_driver` implements connect, disconnect, enable, disable, timing, resolution, WSS get/set callbacks.

## Control Flow
`tvc_probe()` requires device tree, allocates state, finds the upstream source from the first endpoint, initializes PAL timings, fills `dssdev` as `OMAP_DISPLAY_TYPE_VENC`, and registers it with `omapdss_register_display()`. Enable validates connection, applies timings, optionally sets composite type and output polarity for non-DT cases, enables the upstream ATV output, and marks the display active. Remove unregisters, disables, disconnects, and drops the upstream reference.

## Dependencies
The driver depends on platform devices, OF graph lookup through OMAPDSS helpers, and `<video/omapfb_dss.h>`. It requires an upstream device with `ops.atv` callbacks.

## Integration Points
Device-tree compatible strings are `omapdss,svideo-connector` and `omapdss,composite-video-connector`. The display is consumed by the OMAPDSS/fbdev display graph and delegates all hardware work to the upstream ATV output.

## Risks
The file stores an `invert_polarity` field but only uses it for non-DT, while probe rejects non-DT, making that path effectively dead. It assumes the upstream `ops.atv` table is present. Default timings may not match all TV standards or connector configurations.

## Test/Build Signals
Build is selected by `CONFIG_FB_OMAP2_CONNECTOR_ANALOG_TV`. Runtime signals are successful source lookup, display registration, connect/enable transitions, and functional WSS operations through upstream ATV callbacks.
