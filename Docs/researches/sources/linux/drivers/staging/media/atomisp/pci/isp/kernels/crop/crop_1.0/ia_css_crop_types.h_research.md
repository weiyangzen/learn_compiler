# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/crop/crop_1.0/ia_css_crop_types.h

## Purpose
This CSS/API type header belongs to the `crop/crop_1.0` atomisp ISP kernel area and documents the host-side contract for crop window configuration. Its main payload is `struct ia_css_crop_config` plus 1 other struct(s). The in-file comments identify this surface as: Crop frame ISP block: crop frame

## Important APIs and Data Structures
- `struct ia_css_crop_config` fields: `crop_pos`.
- `struct ia_css_crop_configuration` fields: `info`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `ia_css_frame_public.h`, `sh_css_uds.h`.
- Other included contracts referenced by name: `ia_css_frame_public.h`, `sh_css_uds.h`.

## Integration Points
- Integrated through public CSS configuration objects that higher-level camera setup code passes into host encode routines.
- Same-directory companions in this work item: `ia_css_crop.host.c`, `ia_css_crop.host.h`, `ia_css_crop_param.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.

## Test and Build Signals
- Source size: 27 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
