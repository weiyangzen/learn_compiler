# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hpo/Makefile

## Purpose
Registers High Performance Output DisplayPort encoder objects for the AMD Display Core build when floating-point DC support is enabled.

## Important APIs and Data Structures
- `HPO_DCN31` includes DCN3.1 stream and link encoder objects.
- `HPO_DCN32` includes the DCN3.2 link encoder object.
- `HPO_DCN42` includes the DCN4.2 link encoder object.
- Each list is prefixed with `$(AMDDALPATH)/dc/hpo/<generation>/` and appended to `AMD_DISPLAY_FILES`.

## Control Flow
All object list additions are inside `ifdef CONFIG_DRM_AMD_DC_FP`. Make evaluation appends generation-specific object paths to the global AMD display object list.

## Dependencies
It depends on the outer AMD display make system, `AMDDALPATH`, `AMD_DISPLAY_FILES`, and `CONFIG_DRM_AMD_DC_FP`. DCN30 is represented by an empty or externally populated `HPO_DCN30` variable in this file.

## Integration Points
This file is the build bridge for HPO DP link/stream encoders used by DCN3.1, DCN3.2, and DCN4.2 resource construction.

## Risks
Objects are excluded entirely when `CONFIG_DRM_AMD_DC_FP` is not set. Adding a new HPO generation requires adding both object variables and append logic. An empty DCN30 list may be intentional but should be checked if DCN30 HPO files are expected.

## Test and Build Signals
Successful AMDGPU DC builds with `CONFIG_DRM_AMD_DC_FP=y` should compile listed HPO objects. Missing symbol errors for HPO constructor functions would point to Makefile integration or config gating problems.
