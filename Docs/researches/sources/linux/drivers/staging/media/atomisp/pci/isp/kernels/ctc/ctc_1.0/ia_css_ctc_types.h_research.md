# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/ctc/ctc_1.0/ia_css_ctc_types.h

## Purpose
This CSS/API type header belongs to the `ctc/ctc_1.0` atomisp ISP kernel area and documents the host-side contract for chroma tone control. Its main payload is `struct ia_css_ctc_config` plus 1 other struct(s). The in-file comments identify this surface as: @file CSS-API header file for Chroma Tone Control parameters.

## Important APIs and Data Structures
- `struct ia_css_ctc_config` fields: `y0`, `y1`, `y2`, `y3`, `y4`, `y5`, `ce_gain_exp`, `x1`, `x2`, `x3`, `x4`.
- `struct ia_css_ctc_table` fields: `vamem_type`, `data`.
- Enum declarations: `ia_css_vamem_type`.
- Macros/constants: `IA_CSS_CTC_COEF_SHIFT`, `IA_CSS_VAMEM_1_CTC_TABLE_SIZE_LOG2`, `IA_CSS_VAMEM_1_CTC_TABLE_SIZE`, `IA_CSS_VAMEM_2_CTC_TABLE_SIZE_LOG2`, `IA_CSS_VAMEM_2_CTC_TABLE_SIZE`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `linux/bitops.h`.
- Other included contracts referenced by name: `linux/bitops.h`.
- Notable compile-time symbols referenced: `IA_CSS_CTC_COEF_SHIFT`, `IA_CSS_VAMEM_1_CTC_TABLE_SIZE_LOG2`, `IA_CSS_VAMEM_1_CTC_TABLE_SIZE`, `IA_CSS_VAMEM_2_CTC_TABLE_SIZE_LOG2`, `IA_CSS_VAMEM_2_CTC_TABLE_SIZE`, `IA_CSS_VAMEM_TYPE_1`, `IA_CSS_VAMEM_TYPE_2`.

## Integration Points
- Integrated through public CSS configuration objects that higher-level camera setup code passes into host encode routines.
- Same-directory companions in this work item: `ia_css_ctc.host.c`, `ia_css_ctc.host.h`, `ia_css_ctc_param.h`, `ia_css_ctc_table.host.c`, `ia_css_ctc_table.host.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.
- Macro constants may encode table sizes, fractional precision, or hardware limits; consumers must be rebuilt and validated if they change.

## Test and Build Signals
- Source size: 103 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
