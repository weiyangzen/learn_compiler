# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/ynr/ynr_2/ia_css_ynr2_types.h

## Purpose
Declares public CSS API configuration for YNR2/YEE2 luma noise reduction and FC2 fringe control.

## Important APIs/Data Structures
`struct ia_css_ynr_config` holds edge and corner sense gains for dark/bright areas. `struct ia_css_fc_config` holds gain exponent, positive/negative coring thresholds, positive/negative gains, and positive/negative crop limits.

## Control Flow
No executable flow. API values are copied into ISP parameter structs by the host encoder.

## Dependencies
Relies on CSS integer typedefs `u8`, `u16`, and `s16`.

## Integration Points
Used by still-mode YNR2/YEE2 and FC2 configuration.

## Risks
Public comments define tight fixed-point ranges; values outside expected ranges may clip or wrap if callers do not validate earlier. Signed negative crop fields are semantically distinct from positive crop fields.

## Test/Build Signals
Compile validates typedefs. Runtime tests should include default, max positive, and max negative crop/gain cases.
