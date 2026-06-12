# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/dpc2/ia_css_dpc2_param.h

## Purpose
This ISP parameter layout header belongs to the `dpc2` atomisp ISP kernel area and documents the host-side contract for second-generation defect-pixel correction. Its main payload is `struct ia_css_isp_dpc2_params`. The in-file comments identify this surface as: for VMEM_ARRAY

## Important APIs and Data Structures
- `struct ia_css_isp_dpc2_params` fields: `metric1`, `metric2`, `metric3`, `wb_gain_gr`, `wb_gain_r`, `wb_gain_b`, `wb_gain_gb`.
- Macros/constants: `NUM_PLANES`, `MAX_FRAME_SIMDWIDTH`, `DPC2_STATE_INPUT_BUFFER_HEIGHT`, `DPC2_STATE_INPUT_BUFFER_WIDTH`, `DPC2_STATE_LOCAL_DEVIATION_BUFFER_HEIGHT`, `DPC2_STATE_LOCAL_DEVIATION_BUFFER_WIDTH`, `DPC2_STATE_SECOND_MINMAX_BUFFER_HEIGHT`, `DPC2_STATE_SECOND_MINMAX_BUFFER_WIDTH`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `linux/math.h`, `type_support.h`, `vmem.h`.
- Other included contracts referenced by name: `linux/math.h`, `type_support.h`, `vmem.h`.

## Integration Points
- Integrated as the binary parameter contract consumed by host encode code and ISP firmware for this kernel stage.
- Same-directory companions in this work item: `ia_css_dpc2.host.c`, `ia_css_dpc2.host.h`, `ia_css_dpc2_types.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.
- Macro constants may encode table sizes, fractional precision, or hardware limits; consumers must be rebuilt and validated if they change.

## Test and Build Signals
- Source size: 46 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
