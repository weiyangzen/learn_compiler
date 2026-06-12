# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/displays/connector-hdmi.c

## Purpose
This file implements a generic HDMI connector display for OMAP2 OMAPFB DSS. It wraps an upstream HDMI output and exposes timing, EDID, hotplug-detect, HDMI mode, and AVI infoframe operations.

## Important APIs/Data Structures
`struct panel_drv_data` embeds an `omap_dss_device`, upstream `in` device, local device pointer, current timings, and optional HPD GPIO. `hdmic_default_timings` defines 640x480 at 25.175 MHz. `hdmic_driver` provides display callbacks for HDMI connector behavior.

## Control Flow
`hdmic_probe()` requires OF, allocates state, obtains optional `hpd` GPIO, finds the upstream source from the first endpoint, initializes timings, fills `dssdev` as `OMAP_DISPLAY_TYPE_HDMI`, and registers it. Enable applies timings and delegates enable to upstream HDMI ops. Detect reads HPD GPIO if present, otherwise calls upstream detect. EDID, HDMI mode, and infoframe calls are directly forwarded upstream.

## Dependencies
The file depends on GPIO descriptors, platform/OF support, DRM HDMI/EDID structures, and OMAPDSS HDMI operations.

## Integration Points
The OF compatible is `omapdss,hdmi-connector`. It forms the sink-side display node in an OMAPDSS graph and delegates protocol work to the upstream HDMI encoder/controller.

## Risks
No debounce or IRQ handling is implemented for HPD; detection is a sampled GPIO read. The driver assumes upstream `ops.hdmi` methods exist. Default timings are only a fallback and may be overridden by EDID clients.

## Test/Build Signals
Build is selected by `CONFIG_FB_OMAP2_CONNECTOR_HDMI`. Runtime signals include source lookup, display registration, HPD GPIO naming, successful EDID reads, and active display state after upstream HDMI enable.
