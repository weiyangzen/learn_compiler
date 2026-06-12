# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/bnlm/ia_css_bnlm_types.h

## Purpose
This public type header defines the configurable Bayer Non-Linear Mean parameter set.

## Important APIs/Data Structures
`struct ia_css_bnlm_config` contains radial dependency controls, origin and thresholds, exponential approximation coefficients, detail thresholds, match-quality indexes, and many 15/16-entry LUT threshold/value arrays for mu-root, SAD normalization, texture/radius/power, and non-linear groups.

## Control Flow
No implementation exists. Host configuration stores this structure and BNLM encoders transform it into VMEM/DMEM.

## Dependencies
It includes `type_support.h` for integer and bool types.

## Integration Points
BNLM tuning data flows from CSS ISP config storage into `ia_css_bnlm_vmem_encode()` and `ia_css_bnlm_encode()`.

## Risks
Large LUT-heavy configs are easy to partially initialize. The encoder asserts monotonic thresholds, so tuning tools must produce ordered arrays. The comment says ISP2.6.1 uses BNLM, making platform applicability important.

## Test/Build Signals
Build validates public type availability. Runtime validation is BNLM tuning quality and assertion-free LUT encoding.
