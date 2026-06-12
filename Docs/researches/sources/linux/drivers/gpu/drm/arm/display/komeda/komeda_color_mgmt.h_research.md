# Research: sources/linux/drivers/gpu/drm/arm/display/komeda/komeda_color_mgmt.h

## Purpose
This header declares Komeda color-management constants and conversion helpers used by generic pipeline state and D71 register programming.

## Important APIs/data structures
It defines coefficient counts for YUV/RGB conversion, color precision, gamma LUT size, and CTM entries: `KOMEDA_N_YUV2RGB_COEFFS`, `KOMEDA_N_RGB2YUV_COEFFS`, `KOMEDA_COLOR_PRECISION`, `KOMEDA_N_GAMMA_COEFFS`, `KOMEDA_COLOR_LUT_SIZE`, and `KOMEDA_N_CTM_COEFFS`. APIs are `drm_lut_to_fgamma_coeffs()`, `drm_ctm_to_coeffs()`, and `komeda_select_yuv2rgb_coeffs()`.

## Control flow
There is no control flow in the header. It lets CRTC/plane validation store hardware-ready arrays and lets D71 component update write them to registers.

## Dependencies
The header includes `<drm/drm_color_mgmt.h>` for DRM property blob and color types.

## Integration points
It is included by `komeda_pipeline.h`, `komeda_color_mgmt.c`, and D71 component code. Gamma LUT size is exposed to DRM color-management setup in CRTC creation.

## Risks
Changing constants alters hardware programming array sizes and DRM-exposed LUT size. All consumers must agree on coefficient counts.

## Test/build signals
Compile coverage validates array sizes in state structures and D71 writes. Runtime signals are valid gamma/CTM programming and correct advertised LUT size.
