# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_2/ia_css_anr2_param.h

## Purpose
This header defines the ANR2 ISP VMEM parameter layout.

## Important APIs/Data Structures
`struct ia_css_isp_anr2_params` contains `VMEM_ARRAY(data, ANR_PARAM_SIZE * ISP_VEC_NELEMS)`.

## Control Flow
No code executes. The host encoder writes threshold data into this vectorized layout.

## Dependencies
It includes `vmem.h` and `ia_css_anr2_types.h`.

## Integration Points
`ia_css_anr2_vmem_encode()` fills this struct, and generated parameter dispatch writes it into `IA_CSS_ISP_VMEM`.

## Risks
The layout relies on VMEM macro expansion and vector element count. Any mismatch with firmware vector width corrupts ANR2 thresholds.

## Test/Build Signals
Build validates `VMEM_ARRAY` and constants. Runtime validation is correct ANR2 table behavior.
