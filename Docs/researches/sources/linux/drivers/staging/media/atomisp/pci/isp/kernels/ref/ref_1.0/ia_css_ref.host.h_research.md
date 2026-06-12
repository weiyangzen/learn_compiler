# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/ref/ref_1.0/ia_css_ref.host.h

## Purpose
This host interface header belongs to the `ref/ref_1.0` atomisp ISP kernel area and documents the host-side contract for reference-frame buffering. It declares `ia_css_ref_config`, `ia_css_ref_configure`, `ia_css_init_ref_state`. The in-file comments identify this surface as: __IA_CSS_REF_HOST_H

## Important APIs and Data Structures
- Function declarations: `ia_css_ref_config`, `ia_css_ref_configure`, `ia_css_init_ref_state`.

## Control Flow
- This header contributes declarations only; runtime control flow is in the matching host implementation that includes it.

## Dependencies
- Direct includes: `ia_css_frame_public.h`, `ia_css_binary.h`, `ia_css_ref_types.h`, `ia_css_ref_param.h`, `ia_css_ref_state.h`.
- Includes that are also in this work item by basename: `ia_css_ref_types.h`, `ia_css_ref_param.h`, `ia_css_ref_state.h`.
- Other included contracts referenced by name: `ia_css_frame_public.h`, `ia_css_binary.h`.

## Integration Points
- Integrated by host implementation files and by any kernel registration code that needs the declared encode/dump/debug helpers.
- Same-directory companions in this work item: `ia_css_ref.host.c`, `ia_css_ref_param.h`, `ia_css_ref_state.h`, `ia_css_ref_types.h`.

## Risks
- Main risk is contract drift: declarations and layout comments can diverge from the host implementation or firmware expectations.

## Test and Build Signals
- Source size: 30 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
