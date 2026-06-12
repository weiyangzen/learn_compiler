# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/tnr/tnr3/ia_css_tnr3_types.h

## Purpose
This CSS/API type header belongs to the `tnr/tnr3` atomisp ISP kernel area and documents the host-side contract for temporal noise reduction. Its main payload is `struct ia_css_tnr3_kernel_config`. The in-file comments identify this surface as: @file CSS-API header file for Temporal Noise Reduction v3 (TNR3) kernel

## Important APIs and Data Structures
- `struct ia_css_tnr3_kernel_config` fields: `maxfb_y`, `maxfb_u`, `maxfb_v`, `round_adj_y`, `round_adj_u`, `round_adj_v`, `knee_y`, `sigma_y`, `sigma_u`, `sigma_v`, `ref_buf_select`.
- Macros/constants: `_IA_CSS_TNR3_TYPES_H`, `TNR3_NUM_SEGMENTS`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: none.

## Integration Points
- Integrated through public CSS configuration objects that higher-level camera setup code passes into host encode routines.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.
- Macro constants may encode table sizes, fractional precision, or hardware limits; consumers must be rebuilt and validated if they change.

## Test and Build Signals
- Source size: 57 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
