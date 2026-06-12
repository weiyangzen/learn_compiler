# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/qplane/qplane_2/ia_css_qplane.host.h

## Purpose
This host interface header belongs to the `qplane/qplane_2` atomisp ISP kernel area and documents the host-side contract for q-plane conversion. It declares `ia_css_qplane_config`, `ia_css_qplane_configure`. The in-file comments identify this surface as: Cannot be included, since sh_css_internal.h is too generic e.g. for FW generation.

## Important APIs and Data Structures
- Function declarations: `ia_css_qplane_config`, `ia_css_qplane_configure`.

## Control Flow
- This header contributes declarations only; runtime control flow is in the matching host implementation that includes it.

## Dependencies
- Direct includes: `ia_css_frame_public.h`, `ia_css_binary.h`, `sh_css_internal.h`, `ia_css_qplane_types.h`, `ia_css_qplane_param.h`.
- Includes that are also in this work item by basename: `ia_css_qplane_types.h`, `ia_css_qplane_param.h`.
- Other included contracts referenced by name: `ia_css_frame_public.h`, `ia_css_binary.h`, `sh_css_internal.h`.

## Integration Points
- Integrated by host implementation files and by any kernel registration code that needs the declared encode/dump/debug helpers.
- Same-directory companions in this work item: `ia_css_qplane.host.c`, `ia_css_qplane_param.h`, `ia_css_qplane_types.h`.

## Risks
- Main risk is contract drift: declarations and layout comments can diverge from the host implementation or firmware expectations.

## Test and Build Signals
- Source size: 32 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
