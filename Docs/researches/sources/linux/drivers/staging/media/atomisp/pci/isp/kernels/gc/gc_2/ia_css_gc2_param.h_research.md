# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/gc/gc_2/ia_css_gc2_param.h

## Purpose
This ISP parameter layout header belongs to the `gc/gc_2` atomisp ISP kernel area and documents the host-side contract for gamma correction. Its main payload is `struct sh_css_isp_rgb_gamma_vamem_params`. The in-file comments identify this surface as: Extend GC1

## Important APIs and Data Structures
- `struct sh_css_isp_rgb_gamma_vamem_params` fields: `gc`.
- Macros/constants: `SH_CSS_ISP_RGB_GAMMA_TABLE_SIZE`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `type_support.h`, `ia_css_gc2_types.h`, `gc/gc_1.0/ia_css_gc_param.h`, `csc/csc_1.0/ia_css_csc_param.h`.
- Includes that are also in this work item by basename: `ia_css_gc2_types.h`.
- Other included contracts referenced by name: `type_support.h`, `gc/gc_1.0/ia_css_gc_param.h`, `csc/csc_1.0/ia_css_csc_param.h`.
- Notable compile-time symbols referenced: `SH_CSS_ISP_RGB_GAMMA_TABLE_SIZE`, `IA_CSS_VAMEM_1_RGB_GAMMA_TABLE_SIZE`, `IA_CSS_VAMEM_2_RGB_GAMMA_TABLE_SIZE`.

## Integration Points
- Integrated as the binary parameter contract consumed by host encode code and ISP firmware for this kernel stage.
- Same-directory companions in this work item: `ia_css_gc2.host.c`, `ia_css_gc2.host.h`, `ia_css_gc2_table.host.c`, `ia_css_gc2_table.host.h`, `ia_css_gc2_types.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.
- Macro constants may encode table sizes, fractional precision, or hardware limits; consumers must be rebuilt and validated if they change.

## Test and Build Signals
- Source size: 36 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
