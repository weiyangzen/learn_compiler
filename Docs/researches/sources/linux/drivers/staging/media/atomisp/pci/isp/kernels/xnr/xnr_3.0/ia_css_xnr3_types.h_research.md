# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/xnr/xnr_3.0/ia_css_xnr3_types.h

## Purpose
Declares public CSS API types and fixed-point scales for XNR3 noise reduction.

## Important APIs/Data Structures
Defines `IA_CSS_XNR3_SIGMA_SCALE`, `IA_CSS_XNR3_CORING_SCALE`, and `IA_CSS_XNR3_BLENDING_SCALE`. Public structs group sigma values for Y/U/V dark and bright regions, coring values for U/V, blending strength, and aggregate `ia_css_xnr3_config`.

## Control Flow
No executable flow. API users set these values and host encoding converts them to ISP representation.

## Dependencies
Relies on `BIT` macro and standard integer types from included CSS context.

## Integration Points
Used by XNR3 default config and host encoders.

## Risks
All values are fixed-point; wrong scale interpretation changes filtering strength. Blending value `0.0` is documented as bypass while `1.0` applies filtered output.

## Test/Build Signals
Compile validates macro availability. Image-quality tests should check sigma/coring/blending extremes and defaults.
