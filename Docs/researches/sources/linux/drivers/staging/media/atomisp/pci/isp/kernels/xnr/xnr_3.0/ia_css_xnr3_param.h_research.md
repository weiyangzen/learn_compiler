# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/xnr/xnr_3.0/ia_css_xnr3_param.h

## Purpose
Defines ISP-facing XNR3 scalar parameter blocks and VMEM lookup arrays.

## Important APIs/Data Structures
Defines scale factors for alpha, coring, and blending, plus `XNR_FILTER_SIZE` set to 5. Parameter structs include `sh_css_xnr3_alpha_params`, `sh_css_xnr3_coring_params`, `sh_css_xnr3_blending_params`, aggregate `sh_css_isp_xnr3_params`, and VMEM arrays in `sh_css_isp_xnr3_vmem_params`.

## Control Flow
No executable flow. These structs are filled by XNR3 host encoders and consumed by firmware.

## Dependencies
Includes `type_support.h` and `vmem.h` for `VMEM_ARRAY` and vector dimensions.

## Integration Points
Used directly by `ia_css_xnr3_encode()` and `ia_css_xnr3_vmem_encode()`.

## Risks
Fixed-point scale constants must match firmware math. Changing filter size alters diff scaling in the implementation and must stay one of the documented supported sizes.

## Test/Build Signals
Compile catches VMEM macro and `ISP_VEC_NELEMS` availability. Runtime parameter dumps should confirm scalar and VMEM fields are populated.
