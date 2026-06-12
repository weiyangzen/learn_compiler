# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_2/ia_css_anr2.host.c

## Purpose
This file implements VMEM encoding for Advanced Noise Reduction v2 thresholds.

## Important APIs/Data Structures
`ia_css_anr2_vmem_encode()` maps `struct ia_css_anr_thres` into `struct ia_css_isp_anr2_params`. `ia_css_anr2_debug_dtrace()` is a stub.

## Control Flow
The encoder iterates `ANR_PARAM_SIZE` parameter rows and `ISP_VEC_NELEMS` vector elements, copying the flat threshold array into the VMEM array layout. `size` is ignored.

## Dependencies
It includes `ia_css_types.h`, `sh_css_defs.h`, `ia_css_debug.h`, and `ia_css_anr2.host.h`.

## Integration Points
`ia_css_isp_params.c` calls this encoder for VMEM ANR2 blocks. The default table is supplied by `ia_css_anr2_table.host.c`.

## Risks
The nested loops assume `ANR_PARAM_SIZE * ISP_VEC_NELEMS` exactly equals the public threshold array length. The debug function gives no diagnostics, making bad tables harder to inspect.

## Test/Build Signals
Build validates vector and type constants. Runtime signals include ANR2 threshold table updates affecting noise reduction without VMEM layout corruption.
