# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/ynr/ynr_2/ia_css_ynr2_param.h

## Purpose
Defines ISP-facing YNR2/YEE2 and FC2 parameter structures.

## Important APIs/Data Structures
`struct sh_css_isp_yee2_params` contains edge and corner sense gains for dark/bright regions. `struct sh_css_isp_fc_params` contains gain exponent, positive/negative coring, gains, and crop limits.

## Control Flow
No executable flow. Host encoders copy public config fields into these layouts.

## Dependencies
Includes `type_support.h` for `s32`, `u16`, and related CSS types.

## Integration Points
Used by `ia_css_ynr_encode()` and `ia_css_fc_encode()` in YNR2 host code.

## Risks
Mixed signed and unsigned fields matter for negative crop limits. Layout must match FC2 and YEE2 firmware ABI.

## Test/Build Signals
Compile checks field types. Runtime parameter dumps should confirm negative crop values are preserved.
