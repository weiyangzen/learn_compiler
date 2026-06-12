# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/macc/macc1_5/ia_css_macc1_5_param.h

## Purpose
This ISP parameter layout header belongs to the `macc/macc1_5` atomisp ISP kernel area and documents the host-side contract for MACC color correction tables. Its main payload is `struct sh_css_isp_macc1_5_params` plus 1 other struct(s). The in-file comments identify this surface as: MACC

## Important APIs and Data Structures
- `struct sh_css_isp_macc1_5_params` fields: `exp`.
- `struct sh_css_isp_macc1_5_vmem_params` fields: `data`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `type_support.h`, `vmem.h`, `ia_css_macc1_5_types.h`.
- Includes that are also in this work item by basename: `ia_css_macc1_5_types.h`.
- Other included contracts referenced by name: `type_support.h`, `vmem.h`.
- Notable compile-time symbols referenced: `IA_CSS_MACC_NUM_COEFS`, `ISP_NWAY`.

## Integration Points
- Integrated as the binary parameter contract consumed by host encode code and ISP firmware for this kernel stage.
- Same-directory companions in this work item: `ia_css_macc1_5.host.c`, `ia_css_macc1_5.host.h`, `ia_css_macc1_5_table.host.c`, `ia_css_macc1_5_table.host.h`, `ia_css_macc1_5_types.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.

## Test and Build Signals
- Source size: 24 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
