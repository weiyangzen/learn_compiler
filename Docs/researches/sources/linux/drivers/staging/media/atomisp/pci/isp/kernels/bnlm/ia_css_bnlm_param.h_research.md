# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/bnlm/ia_css_bnlm_param.h

## Purpose
This header defines BNLM firmware parameter layouts for VMEM LUTs and DMEM scalar settings.

## Important APIs/Data Structures
`struct bnlm_lut` stores vectorized thresholds and values. `struct bnlm_vmem_params` contains multiple LUTs, thresholds, match-quality indexes, division approximation data, and powers-of-two. `struct bnlm_dmem_params` stores radial enable/origin, min thresholds, and exponential approximation coefficients.

## Control Flow
No code executes. Host BNLM encoders fill these layouts before firmware consumes them.

## Dependencies
It includes `type_support.h` and `vmem.h` for `VMEM_ARRAY`.

## Integration Points
`ia_css_bnlm_vmem_encode()` and `ia_css_bnlm_encode()` write these structs into binary memory parameter regions.

## Risks
The VMEM shape is tightly bound to `ISP_VEC_NELEMS`; vector width drift breaks table layout. The `power_of_2` field compensates for missing per-lane shift instructions on 240x hardware, so removing it affects firmware algorithm assumptions.

## Test/Build Signals
Build validates VMEM macro expansion. Runtime validation is correct BNLM denoise behavior and no firmware parameter-size mismatch.
