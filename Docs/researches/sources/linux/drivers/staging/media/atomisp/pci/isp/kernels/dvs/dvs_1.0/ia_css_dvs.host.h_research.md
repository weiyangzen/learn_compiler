# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/dvs/dvs_1.0/ia_css_dvs.host.h

## Purpose
This host interface header belongs to the `dvs/dvs_1.0` atomisp ISP kernel area and documents the host-side contract for digital video stabilization. It declares `ia_css_dvs_config`, `ia_css_dvs_configure`. The in-file comments identify this surface as: For bilinear interpolation, we need to add +1 to input block height calculation. For bicubic interpolation, we will need to add +3 instaed

## Important APIs and Data Structures
- Function declarations: `ia_css_dvs_config`, `ia_css_dvs_configure`.
- Macros/constants: `DVS_GDC_BLI_INTERP_ENVELOPE`, `DVS_GDC_BCI_INTERP_ENVELOPE`.

## Control Flow
- This header contributes declarations only; runtime control flow is in the matching host implementation that includes it.

## Dependencies
- Direct includes: `ia_css_frame_public.h`, `ia_css_binary.h`, `sh_css_params.h`, `ia_css_types.h`, `ia_css_dvs_types.h`, `ia_css_dvs_param.h`.
- Includes that are also in this work item by basename: `ia_css_dvs_types.h`, `ia_css_dvs_param.h`.
- Other included contracts referenced by name: `ia_css_frame_public.h`, `ia_css_binary.h`, `sh_css_params.h`, `ia_css_types.h`.

## Integration Points
- Integrated by host implementation files and by any kernel registration code that needs the declared encode/dump/debug helpers.
- Same-directory companions in this work item: `ia_css_dvs.host.c`, `ia_css_dvs_param.h`, `ia_css_dvs_types.h`.

## Risks
- Macro constants may encode table sizes, fractional precision, or hardware limits; consumers must be rebuilt and validated if they change.

## Test and Build Signals
- Source size: 51 lines; generated report is based only on this listed file and its literal include/declaration text.
- Header has include guards, so build coverage should detect duplicate declaration or guard-name regressions.
- Build signal: consumers should compile with this header alone after its direct includes, catching missing type definitions or stale prototypes.
