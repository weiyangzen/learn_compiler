# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/ctc/ctc2/ia_css_ctc2_param.h

## Purpose
This ISP parameter layout header belongs to the `ctc/ctc2` atomisp ISP kernel area and documents the host-side contract for chroma tone control. Its main payload is `struct ia_css_isp_ctc2_vmem_params` plus 1 other struct(s). The in-file comments identify this surface as: needed for VMEM_ARRAY

## Important APIs and Data Structures
- `struct ia_css_isp_ctc2_vmem_params` fields: `y_x`, `y_y`, `e_y_slope`.
- `struct ia_css_isp_ctc2_dmem_params` fields: `uv_y0`, `uv_y1`, `uv_x0`, `uv_x1`, `uv_dydx`.
- Macros/constants: `IA_CSS_CTC_COEF_SHIFT`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `vmem.h`.
- Other included contracts referenced by name: `vmem.h`.
- Notable compile-time symbols referenced: `IA_CSS_CTC_COEF_SHIFT`, `ISP_VEC_NELEMS`.

## Integration Points
- Integrated as the binary parameter contract consumed by host encode code and ISP firmware for this kernel stage.
- Same-directory companions in this work item: `ia_css_ctc2.host.c`, `ia_css_ctc2.host.h`, `ia_css_ctc2_types.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.
- Macro constants may encode table sizes, fractional precision, or hardware limits; consumers must be rebuilt and validated if they change.

## Test and Build Signals
- Source size: 41 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
