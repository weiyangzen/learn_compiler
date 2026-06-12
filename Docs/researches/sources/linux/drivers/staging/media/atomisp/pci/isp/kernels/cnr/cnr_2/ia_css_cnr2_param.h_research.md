# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/cnr/cnr_2/ia_css_cnr2_param.h

## Purpose
This ISP parameter layout header belongs to the `cnr/cnr_2` atomisp ISP kernel area and documents the host-side contract for chroma noise reduction. Its main payload is `struct sh_css_isp_cnr_params`. The in-file comments identify this surface as: CNR (Chroma Noise Reduction)

## Important APIs and Data Structures
- `struct sh_css_isp_cnr_params` fields: `coring_u`, `coring_v`, `sense_gain_vy`, `sense_gain_vu`, `sense_gain_vv`, `sense_gain_hy`, `sense_gain_hu`, `sense_gain_hv`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `type_support.h`.
- Other included contracts referenced by name: `type_support.h`.

## Integration Points
- Integrated as the binary parameter contract consumed by host encode code and ISP firmware for this kernel stage.
- Same-directory companions in this work item: `ia_css_cnr2.host.c`, `ia_css_cnr2.host.h`, `ia_css_cnr2_types.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.

## Test and Build Signals
- Source size: 25 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
