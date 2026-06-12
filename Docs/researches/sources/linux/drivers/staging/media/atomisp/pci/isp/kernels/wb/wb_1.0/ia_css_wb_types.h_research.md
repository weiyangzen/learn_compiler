# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/wb/wb_1.0/ia_css_wb_types.h

## Purpose
Declares the public CSS API white balance configuration.

## Important APIs/Data Structures
`struct ia_css_wb_config` holds a common `integer_bits` exponent and four color-plane gain significands: `gr`, `r`, `b`, and `gb`. Comments document the fixed-point interpretation and default ineffective values.

## Control Flow
No executable code. Values are supplied through CSS configuration APIs and encoded into ISP parameters.

## Dependencies
Uses `u32` from the surrounding CSS type environment.

## Integration Points
Consumed by `ia_css_wb_encode()` and public image-processing configuration code.

## Risks
Public gain values depend on `integer_bits`; inconsistent settings can clip or misrepresent channel gains.

## Test/Build Signals
Compile confirms type visibility. Image-quality tests should cover neutral and color-shifted gains.
