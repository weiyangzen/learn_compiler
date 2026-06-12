# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/crop/crop_1.0/ia_css_crop.host.h

## Purpose
This host interface header belongs to the `crop/crop_1.0` atomisp ISP kernel area and documents the host-side contract for crop window configuration. It declares `ia_css_crop_encode`, `ia_css_crop_config`, `ia_css_crop_configure`. The in-file comments identify this surface as: __IA_CSS_CROP_HOST_H

## Important APIs and Data Structures
- Function declarations: `ia_css_crop_encode`, `ia_css_crop_config`, `ia_css_crop_configure`.

## Control Flow
- This header contributes declarations only; runtime control flow is in the matching host implementation that includes it.

## Dependencies
- Direct includes: `ia_css_frame_public.h`, `ia_css_binary.h`, `ia_css_crop_types.h`, `ia_css_crop_param.h`.
- Includes that are also in this work item by basename: `ia_css_crop_types.h`, `ia_css_crop_param.h`.
- Other included contracts referenced by name: `ia_css_frame_public.h`, `ia_css_binary.h`.

## Integration Points
- Integrated by host implementation files and by any kernel registration code that needs the declared encode/dump/debug helpers.
- Same-directory companions in this work item: `ia_css_crop.host.c`, `ia_css_crop_param.h`, `ia_css_crop_types.h`.

## Risks
- Main risk is contract drift: declarations and layout comments can diverge from the host implementation or firmware expectations.

## Test and Build Signals
- Source size: 30 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
