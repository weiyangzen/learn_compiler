# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/gc/gc_1.0/ia_css_gc_types.h

## Purpose
This CSS/API type header belongs to the `gc/gc_1.0` atomisp ISP kernel area and documents the host-side contract for gamma correction. Its main payload is `struct ia_css_gamma_table` plus 3 other struct(s). The in-file comments identify this surface as: @file CSS-API header file for Gamma Correction parameters.

## Important APIs and Data Structures
- `struct ia_css_gamma_table` fields: `vamem_type`, `data`.
- `struct ia_css_gc_config` fields: `gain_k1`, `gain_k2`.
- `struct ia_css_ce_config` fields: `uv_level_min`, `uv_level_max`.
- `struct ia_css_macc_config` fields: `exp`.
- Macros/constants: `IA_CSS_GAMMA_GAIN_K_SHIFT`, `IA_CSS_VAMEM_1_GAMMA_TABLE_SIZE_LOG2`, `IA_CSS_VAMEM_1_GAMMA_TABLE_SIZE`, `IA_CSS_VAMEM_2_GAMMA_TABLE_SIZE_LOG2`, `IA_CSS_VAMEM_2_GAMMA_TABLE_SIZE`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `isp/kernels/ctc/ctc_1.0/ia_css_ctc_types.h`.
- Other included contracts referenced by name: `isp/kernels/ctc/ctc_1.0/ia_css_ctc_types.h`.
- Notable compile-time symbols referenced: `IA_CSS_GAMMA_GAIN_K_SHIFT`, `IA_CSS_VAMEM_1_GAMMA_TABLE_SIZE_LOG2`, `IA_CSS_VAMEM_1_GAMMA_TABLE_SIZE`, `IA_CSS_VAMEM_2_GAMMA_TABLE_SIZE_LOG2`, `IA_CSS_VAMEM_2_GAMMA_TABLE_SIZE`, `IA_CSS_VAMEM_TYPE_1`, `IA_CSS_VAMEM_TYPE_2`.

## Integration Points
- Integrated through public CSS configuration objects that higher-level camera setup code passes into host encode routines.
- Same-directory companions in this work item: `ia_css_gc.host.c`, `ia_css_gc.host.h`, `ia_css_gc_param.h`, `ia_css_gc_table.host.c`, `ia_css_gc_table.host.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.
- Macro constants may encode table sizes, fractional precision, or hardware limits; consumers must be rebuilt and validated if they change.

## Test and Build Signals
- Source size: 90 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
