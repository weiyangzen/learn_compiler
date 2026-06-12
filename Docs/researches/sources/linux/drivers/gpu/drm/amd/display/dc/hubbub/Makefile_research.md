# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubbub/Makefile

## Purpose
Adds generation-specific hubbub memory hub objects to the AMD Display Core build when floating-point DC support is enabled.

## Important APIs and Data Structures
- Object lists are declared for DCN10, DCN20, DCN201, DCN21, DCN30, DCN301, DCN31, DCN32, DCN35, DCN401, and DCN42.
- Each list is prefixed with `$(AMDDALPATH)/dc/hubbub/<generation>/`.
- All generated paths are appended to `AMD_DISPLAY_FILES`.

## Control Flow
The entire file is gated by `ifdef CONFIG_DRM_AMD_DC_FP`. Make evaluation defines per-generation object names, expands paths, and appends them to the global display file list.

## Dependencies
It depends on the outer AMD display make system, `AMDDALPATH`, `AMD_DISPLAY_FILES`, and `CONFIG_DRM_AMD_DC_FP`.

## Integration Points
This is the build entry for hubbub memory hub programming across DCN generations, including the source files covered in this work item.

## Risks
No object in this file builds when `CONFIG_DRM_AMD_DC_FP` is disabled. New generation directories require manual object list updates. A mismatch between object list and actual source filename causes build failure or missing constructors.

## Test and Build Signals
Successful AMDGPU DC builds compile the listed hubbub objects for enabled configurations. Linker errors around `hubbub*_construct` or hubbub function symbols would point at this file or its inclusion path.
