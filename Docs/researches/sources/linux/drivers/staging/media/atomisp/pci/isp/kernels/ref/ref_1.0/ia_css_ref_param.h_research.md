# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/ref/ref_1.0/ia_css_ref_param.h

## Purpose
This ISP parameter layout header belongs to the `ref/ref_1.0` atomisp ISP kernel area and documents the host-side contract for reference-frame buffering. Its main payload is `struct ia_css_ref_configuration` plus 1 other struct(s). The in-file comments identify this surface as: Reference frame

## Important APIs and Data Structures
- `struct ia_css_ref_configuration` fields: `ref_frames`, `dvs_frame_delay`.
- `struct sh_css_isp_ref_isp_config` fields: `width_a_over_b`, `port_b`, `ref_frame_addr_y`, `ref_frame_addr_c`, `dvs_frame_delay`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `type_support.h`, `sh_css_defs.h`, `dma.h`.
- Other included contracts referenced by name: `type_support.h`, `sh_css_defs.h`, `dma.h`.

## Integration Points
- Integrated as the binary parameter contract consumed by host encode code and ISP firmware for this kernel stage.
- Same-directory companions in this work item: `ia_css_ref.host.c`, `ia_css_ref.host.h`, `ia_css_ref_state.h`, `ia_css_ref_types.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.

## Test and Build Signals
- Source size: 29 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
