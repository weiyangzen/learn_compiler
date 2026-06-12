# Research: sources/linux/drivers/gpu/drm/gma500/cdv_device.h

## Purpose
This header declares Cedarview display helper objects and output initialization functions shared across the gma500 Cedarview files.

## Important APIs/Data Structures
It declares `cdv_intel_helper_funcs`, `cdv_clock_funcs`, CRT/LVDS/HDMI init functions, `cdv_intel_crtc_mode_get()`, `cdv_update_wm()`, and `cdv_disable_sr()`. It forward-declares DRM CRTC/device and the psb mode-device structure.

## Control Flow
No runtime logic is present. The header provides cross-file linkage among Cedarview device setup, CRTC programming, and output connector files.

## Dependencies
Depends on DRM core types and local gma clock structures through including files. It is consumed by Cedarview implementation files and common setup code.

## Integration Points
`cdv_device.c` uses the declared output init functions and helper/clock tables in `cdv_chip_ops`. Output files implement the connector init functions. `cdv_intel_display.c` implements the CRTC helper and clock functions.

## Risks
The header exposes only a subset of Cedarview internals; DP init is declared elsewhere or through existing prototypes outside this file, so include relationships need care. Function declarations use `extern` style and must remain synchronized with implementation signatures.

## Test/Build Signals
Compile-time signal is successful linkage of Cedarview objects. Runtime signal is `cdv_chip_ops` dispatching into the declared helpers correctly for mode setting and output setup.
