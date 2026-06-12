# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/displays/connector-dvi.c

## Purpose
This file implements a generic DVI connector display for OMAP2 OMAPFB DSS. It wraps an upstream DVI output, supplies fallback VGA timings, optionally reads EDID through a DDC I2C adapter, and exposes detect/read-edid callbacks.

## Important APIs/Data Structures
`struct panel_drv_data` embeds an `omap_dss_device`, upstream `in` device, current timings, and optional `i2c_adapter`. `dvic_default_timings` defines 640x480 timings and signal polarity. `dvic_driver` provides connect/disconnect, enable/disable, timings, resolution, EDID read, and detect operations.

## Control Flow
`dvic_probe()` requires OF, allocates state, calls `dvic_probe_of()` to find the upstream source and optional `ddc-i2c-bus`, initializes default timings, registers the display, and unwinds source/I2C references on failure. EDID reads use `dvic_ddc_read()` with three retries around two-message I2C transfers. Enable applies timings then enables the upstream DVI output.

## Dependencies
The driver depends on I2C, DRM EDID constants such as `EDID_LENGTH` and `DDC_ADDR`, platform/OF helpers, and OMAPDSS DVI operations.

## Integration Points
The OF compatible is `omapdss,dvi-connector`. It connects to an upstream DVI encoder/output and returns EDID data to OMAPDSS/fbdev clients. `displays/Kconfig` requires I2C for this driver.

## Risks
If no DDC adapter is present, detect returns true, so hotplug status is optimistic. EDID extension handling only reads a second block if the caller buffer is large enough and extension count is nonzero. Upstream references and I2C adapter references must be released on all probe/remove paths.

## Test/Build Signals
Build is selected by `CONFIG_FB_OMAP2_CONNECTOR_DVI`. Runtime signals include successful OF source lookup, optional DDC adapter acquisition, display registration, successful EDID block reads, and timing validation through upstream DVI callbacks.
