# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/qplane/qplane_2/ia_css_qplane_types.h

## Purpose
This CSS/API type header belongs to the `qplane/qplane_2` atomisp ISP kernel area and documents the host-side contract for q-plane conversion. Its main payload is `struct ia_css_qplane_configuration`. The in-file comments identify this surface as: qplane frame ISP block: qplane frame

## Important APIs and Data Structures
- `struct ia_css_qplane_configuration` fields: `pipe`, `info`.

## Control Flow
- This header is declarative: downstream encode/setup code reads these fields or constants when constructing ISP binary parameters.

## Dependencies
- Direct includes: `ia_css_frame_public.h`, `sh_css_internal.h`.
- Other included contracts referenced by name: `ia_css_frame_public.h`, `sh_css_internal.h`.

## Integration Points
- Integrated through public CSS configuration objects that higher-level camera setup code passes into host encode routines.
- Same-directory companions in this work item: `ia_css_qplane.host.c`, `ia_css_qplane.host.h`, `ia_css_qplane_param.h`.

## Risks
- Parameter struct layout is part of the host/ISP firmware ABI; changing field order, signedness, or width can silently corrupt firmware interpretation.

## Test and Build Signals
- Source size: 24 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
