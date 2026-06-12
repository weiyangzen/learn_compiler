# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/displays/encoder-opa362.c

## Purpose
This file implements an OPA362 analog video amplifier/output stage for the OMAP2 OMAPFB DSS graph. It registers as an ATV output that forwards most operations to an upstream ATV device while controlling an optional enable GPIO.

## Important APIs/Data Structures
`struct panel_drv_data` embeds an `omap_dss_device`, upstream `in` device, optional `enable_gpio`, and timings. `opa362_atv_ops` implements ATV output operations: connect, disconnect, enable, disable, timing get/set/check, and set-type.

## Control Flow
`opa362_probe()` requires a device-tree node, gets optional `enable` GPIO, finds the upstream source, fills the output `dssdev` as VENC input/output type, and registers it with `omapdss_register_output()`. Connect delegates to upstream ATV connect and links `dst->src`/`dssdev->dst`. Enable applies timings, enables upstream ATV, asserts the amplifier GPIO, and marks the output active. Disable deasserts GPIO before disabling upstream.

## Dependencies
The driver depends on GPIO descriptors, OF/platform device matching, and OMAPDSS ATV operations.

## Integration Points
The OF compatible is `omapdss,ti,opa362`. It is an intermediate output node between an upstream VENC/ATV source and a downstream connector display. Downstream connectors call its ATV ops.

## Risks
`opa362_set_type()` only warns if the requested type is not composite and otherwise ignores type configuration. Remove warns but still cleans up if the output is enabled or connected. The optional GPIO means boards without it rely entirely on upstream output power sequencing.

## Test/Build Signals
Build is selected by `CONFIG_FB_OMAP2_ENCODER_OPA362`. Runtime signals include output registration, graph connection to an analog TV connector, enable GPIO assertion, and successful timing validation through the upstream ATV source.
