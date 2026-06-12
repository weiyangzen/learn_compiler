# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/de/de_1.0/ia_css_de_param.h

## Purpose
This ISP parameter layout header belongs to the `de/de_1.0` atomisp ISP kernel area and documents the host-side contract for demosaic enhancement. Its main payload is `struct sh_css_isp_de_params`. The in-file comments identify this surface as: DE (Demosaic)

## Important APIs and Data Structures
- `struct sh_css_isp_de_params` fields: `pixelnoise`, `c1_coring_threshold`, `c2_coring_threshold`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `type_support.h`.
- Other included contracts referenced by name: `type_support.h`.

## Integration Points
- Integrated as the binary parameter contract consumed by host encode code and ISP firmware for this kernel stage.
- Same-directory companions in this work item: `ia_css_de.host.c`, `ia_css_de.host.h`, `ia_css_de_types.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.

## Test and Build Signals
- Source size: 20 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
