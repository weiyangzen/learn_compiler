# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/ctc/ctc_1.0/ia_css_ctc_param.h

## Purpose
This ISP parameter layout header belongs to the `ctc/ctc_1.0` atomisp ISP kernel area and documents the host-side contract for chroma tone control. Its main payload is `struct sh_css_isp_ctc_vamem_params`. The in-file comments identify this surface as: For pipe generation, the size is not relevant

## Important APIs and Data Structures
- `struct sh_css_isp_ctc_vamem_params` fields: `ctc`.
- Macros/constants: `SH_CSS_ISP_CTC_TABLE_SIZE_LOG2`, `SH_CSS_ISP_CTC_TABLE_SIZE`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `type_support.h`, `system_global.h`, `ia_css_ctc_types.h`.
- Includes that are also in this work item by basename: `ia_css_ctc_types.h`.
- Other included contracts referenced by name: `type_support.h`, `system_global.h`.
- Notable compile-time symbols referenced: `SH_CSS_ISP_CTC_TABLE_SIZE_LOG2`, `IA_CSS_VAMEM_2_CTC_TABLE_SIZE_LOG2`, `SH_CSS_ISP_CTC_TABLE_SIZE`, `IA_CSS_VAMEM_2_CTC_TABLE_SIZE`.

## Integration Points
- Integrated as the binary parameter contract consumed by host encode code and ISP firmware for this kernel stage.
- Same-directory companions in this work item: `ia_css_ctc.host.c`, `ia_css_ctc.host.h`, `ia_css_ctc_table.host.c`, `ia_css_ctc_table.host.h`, `ia_css_ctc_types.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.
- Macro constants may encode table sizes, fractional precision, or hardware limits; consumers must be rebuilt and validated if they change.

## Test and Build Signals
- Source size: 30 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
