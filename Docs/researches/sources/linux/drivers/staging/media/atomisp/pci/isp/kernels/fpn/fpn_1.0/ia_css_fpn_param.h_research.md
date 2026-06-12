# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/fpn/fpn_1.0/ia_css_fpn_param.h

## Purpose
This ISP parameter layout header belongs to the `fpn/fpn_1.0` atomisp ISP kernel area and documents the host-side contract for fixed-pattern noise correction. Its main payload is `struct sh_css_isp_fpn_params` plus 1 other struct(s). The in-file comments identify this surface as: FPNR (Fixed Pattern Noise Reduction)

## Important APIs and Data Structures
- `struct sh_css_isp_fpn_params` fields: `shift`, `enabled`.
- `struct sh_css_isp_fpn_isp_config` fields: `width_a_over_b`, `port_b`.
- Macros/constants: `FPN_BITS_PER_PIXEL`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `type_support.h`, `dma.h`.
- Other included contracts referenced by name: `type_support.h`, `dma.h`.

## Integration Points
- Integrated as the binary parameter contract consumed by host encode code and ISP firmware for this kernel stage.
- Same-directory companions in this work item: `ia_css_fpn.host.c`, `ia_css_fpn.host.h`, `ia_css_fpn_types.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.
- Macro constants may encode table sizes, fractional precision, or hardware limits; consumers must be rebuilt and validated if they change.

## Test and Build Signals
- Source size: 28 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
