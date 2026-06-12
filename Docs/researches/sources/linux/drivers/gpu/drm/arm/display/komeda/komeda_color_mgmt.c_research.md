# Research: sources/linux/drivers/gpu/drm/arm/display/komeda/komeda_color_mgmt.c

## Purpose
This file converts DRM color-management properties into Komeda hardware coefficient arrays and supplies built-in YUV-to-RGB matrices for common encodings/ranges.

## Important APIs/data structures
Exported APIs are `komeda_select_yuv2rgb_coeffs()`, `drm_lut_to_fgamma_coeffs()`, and `drm_ctm_to_coeffs()`. Static data includes BT.601/BT.709 limited/full-range matrices, a BT.2020 matrix, and `struct gamma_curve_sector` entries that sample the DRM LUT into 65 forward-gamma coefficients.

## Control flow
Layer update paths request YUV-to-RGB coefficients based on plane color encoding/range. CRTC atomic validation converts gamma LUT and CTM blobs into `komeda_improc_state`; D71 IPS update later writes those coefficients to hardware when color management changes.

## Dependencies
It depends on `komeda_color_mgmt.h` and DRM color-management helpers such as `drm_color_lut_extract()` and `drm_color_ctm_s31_32_to_qm_n()`.

## Integration points
`komeda_pipeline_state.c` calls the LUT/CTM conversion helpers for improc state. `d71_component.c` calls YUV matrix selection for layer YUV input conversion and writes improc gamma/CTM coefficients.

## Risks
Coefficient precision is fixed at 12 bits and matrix values are hardware-specific. `komeda_select_yuv2rgb_coeffs()` returns `NULL` for unsupported encodings, so callers must not pass unsupported plane properties. LUT sampling assumes the blob contains entries up to the highest sampled index.

## Test/build signals
Build signals are successful DRM color helper references. Runtime signals include correct YUV color reproduction, gamma/CTM changes taking effect, and no faults when color-management blobs are absent.
