# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/csc/csc_1.0/ia_css_csc_param.h

## Purpose
This ISP parameter layout header belongs to the `csc/csc_1.0` atomisp ISP kernel area and documents the host-side contract for color-space conversion/color correction. Its main payload is `struct sh_css_isp_csc_params`. The in-file comments identify this surface as: CSC (Color Space Conversion)

## Important APIs and Data Structures
- `struct sh_css_isp_csc_params` fields: `m_shift`, `m00`, `m01`, `m02`, `m10`, `m11`, `m12`, `m20`, `m21`, `m22`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `type_support.h`.
- Other included contracts referenced by name: `type_support.h`.

## Integration Points
- Integrated as the binary parameter contract consumed by host encode code and ISP firmware for this kernel stage.
- Same-directory companions in this work item: `ia_css_csc.host.c`, `ia_css_csc.host.h`, `ia_css_csc_types.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.

## Test and Build Signals
- Source size: 26 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
