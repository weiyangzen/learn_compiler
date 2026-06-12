# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/crop/crop_1.0/ia_css_crop_param.h

## Purpose
This ISP parameter layout header belongs to the `crop/crop_1.0` atomisp ISP kernel area and documents the host-side contract for crop window configuration. Its main payload is `struct sh_css_isp_crop_isp_config` plus 1 other struct(s). The in-file comments identify this surface as: sh_css_crop_pos

## Important APIs and Data Structures
- `struct sh_css_isp_crop_isp_config` fields: `width_a_over_b`, `port_b`.
- `struct sh_css_isp_crop_isp_params` fields: `crop_pos`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `type_support.h`, `dma.h`, `sh_css_internal.h`.
- Other included contracts referenced by name: `type_support.h`, `dma.h`, `sh_css_internal.h`.

## Integration Points
- Integrated as the binary parameter contract consumed by host encode code and ISP firmware for this kernel stage.
- Same-directory companions in this work item: `ia_css_crop.host.c`, `ia_css_crop.host.h`, `ia_css_crop_types.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.

## Test and Build Signals
- Source size: 25 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
