# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/hdmi_common.c

## Purpose
This file provides shared HDMI helper logic used by OMAP4 and OMAP5 HDMI drivers: device-tree lane parsing and HDMI audio clock regeneration parameter calculation.

## Important APIs/data structures
Public APIs are `hdmi_parse_lanes_of()` and `hdmi_compute_acr()`. `hdmi_parse_lanes_of()` consumes a DT endpoint `"lanes"` property and fills `struct hdmi_phy_data`; if the property is absent it applies the default straight-through lane order. `hdmi_compute_acr()` returns HDMI ACR `N` and `CTS` values for a pixel clock and audio sample frequency.

## Control flow
`hdmi_parse_lanes_of()` looks for the endpoint `lanes` property, validates that it contains eight `u32` values, reads them, and delegates validation/mapping to `hdmi_phy_parse_lanes()`. Without the property it passes `{0,1,2,3,4,5,6,7}` as the default. `hdmi_compute_acr()` validates output pointers, selects HDMI-spec `N` values for common sample rates, optionally applies a deep-color correction path, and calculates CTS from pixel clock, N, deep-color percentage, and sample frequency.

## Dependencies
The file depends on Linux OF property helpers, `video/omapfb_dss.h`, and `hdmi.h`. Lane parsing depends on `hdmi_phy_parse_lanes()` from `hdmi_phy.c`. ACR consumers are `hdmi4_core.c` and `hdmi5_core.c`.

## Integration points
`hdmi5.c` calls `hdmi_parse_lanes_of()` during DT probe to configure PHY lane swap/polarity before PHY enable. Both HDMI core implementations call `hdmi_compute_acr()` before programming audio N/CTS registers.

## Risks
The deep-color value is hard-coded to `100`, so deep-color correction is effectively disabled until that TODO is implemented. CTS calculation uses integer arithmetic and assumes input pixel clock/sample rates are sane. DT lane parsing rejects anything except exactly eight cells, so bindings must match the expected four differential pairs. Missing or malformed lane data can prevent HDMI bind or PHY setup.

## Test/build signals
Build requires HDMI PHY declarations from `hdmi.h`. Runtime signals include successful DT probe with default or explicit lane maps and working HDMI audio for 32/44.1/48/88.2/96/176.4/192 kHz sample rates. Error logs include bad lane count, failed lane data read, and failed lane parse.
