# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/ynr/ynr_2/ia_css_ynr2.host.h

## Purpose
Declares host APIs for YNR2/YEE2 and Fringe Control parameter encoding and debug output.

## Important APIs/Data Structures
Exports `default_ynr_config`, `default_fc_config`, `ia_css_ynr_encode()`, `ia_css_fc_encode()`, dump functions, and debug trace functions.

## Control Flow
No executable flow. The API exposes separate YNR/YEE2 and FC2 parameter paths.

## Dependencies
Includes `ia_css_ynr2_types.h` and `ia_css_ynr2_param.h`.

## Integration Points
Used by still-mode ISP parameter setup where YNR2 and FC2 are active.

## Risks
Function names overlap with YNR1 concepts but use different parameter structs; callers must include the correct generation header.

## Test/Build Signals
Compile catches generation mismatch through struct pointer types. Link tests should confirm all declared dump/debug APIs resolve.
