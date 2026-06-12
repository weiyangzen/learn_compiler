# Research: sources/linux/drivers/gpu/drm/omapdrm/dss/hdmi_common.c

## Purpose
This file implements shared HDMI helpers for device-tree lane parsing and HDMI audio clock regeneration (ACR) parameter calculation.

## Important APIs/Data Structures
`hdmi_parse_lanes_of()` reads an endpoint `lanes` property into an eight-entry lane/polarity descriptor and calls `hdmi_phy_parse_lanes()`, or uses the default lane order `{0,1,2,3,4,5,6,7}`. `hdmi_compute_acr()` validates sample frequency, selects HDMI N values, handles a future deep-color correction path, and computes CTS from pixel clock, N, deep-color percentage, and sample rate.

## Control Flow
Lane parsing first checks whether the endpoint has a `lanes` property. If present, it enforces exactly eight `u32` cells, reads them, and delegates validation to the PHY parser; otherwise it applies the default mapping and warns if default parsing fails. ACR calculation validates output pointers, fixes deep color to 100 percent, decides whether deep-color correction applies, chooses N for the requested sample rate, calculates CTS, and returns `0` or `-EINVAL`.

## Dependencies
The file depends on Linux OF property APIs, platform device error reporting, `omapdss.h`, and `hdmi.h`. It integrates directly with `hdmi_phy_parse_lanes()` from `hdmi_phy.c` and with HDMI audio configuration in HDMI4/HDMI5 core code.

## Integration Points
Top-level HDMI platform drivers call `hdmi_parse_lanes_of()` from endpoint parsing before PHY initialization. HDMI audio paths call `hdmi_compute_acr()` while programming audio N/CTS registers.

## Risks
The lane parser requires exactly eight lane cells and will reject any alternate binding shape. `hdmi_compute_acr()` currently hard-codes no deep color, so deep-color support would need a real mode query. CTS uses integer arithmetic and assumes pixel clock/sample rates passed in the expected units. Unsupported sample frequencies fail audio setup.

## Test/Build Signals
Build signals are compilation of HDMI drivers using these helpers. Runtime signals include successful probe with default or explicit lane mappings, lane parse errors for malformed DT, and valid HDMI audio lock at supported sample frequencies.
