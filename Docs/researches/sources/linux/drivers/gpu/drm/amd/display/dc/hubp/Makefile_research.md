# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubp/Makefile

## Purpose
This Makefile contributes HUBP object files to the AMD display build when floating-point DC display support is enabled. It enumerates HUBP implementations by DCN generation and appends the corresponding object paths to `AMD_DISPLAY_FILES`.

## Important APIs/Data Structures
- The entire file is guarded by `ifdef CONFIG_DRM_AMD_DC_FP`.
- Per-generation variables define object names: `HUBP_DCN10`, `HUBP_DCN20`, `HUBP_DCN201`, `HUBP_DCN21`, `HUBP_DCN30`, `HUBP_DCN31`, `HUBP_DCN32`, `HUBP_DCN35`, `HUBP_DCN401`, and `HUBP_DCN42`.
- Each `AMD_DAL_HUBP_DCN*` variable prepends `$(AMDDALPATH)/dc/hubp/<generation>/` to the object list.
- `AMD_DISPLAY_FILES += ...` appends each generation-specific object list to the larger AMD display build file set.

## Control Flow
Make evaluation is linear inside the `CONFIG_DRM_AMD_DC_FP` guard. For each DCN generation, the Makefile defines the local object list, creates a full path list with `addprefix`, and appends it to `AMD_DISPLAY_FILES`.

## Dependencies
- Depends on the parent AMD display build system defining `CONFIG_DRM_AMD_DC_FP`, `AMDDALPATH`, and `AMD_DISPLAY_FILES`.
- Depends on object source files existing in generation directories such as `dc/hubp/dcn32/dcn32_hubp.o` and `dc/hubp/dcn42/dcn42_hubp.o`.

## Integration Points
- This file is included by the AMD display build system to select HUBP objects.
- The generation list tracks the hardware support matrix alongside corresponding Hubbub, DPP, MPC, and resource files elsewhere in the display tree.
- DCN401 and DCN42 entries integrate newer HUBP implementations into the same object aggregation pattern as older DCN generations.

## Risks
- If a generation's source file is renamed or removed without updating this Makefile, the build will fail with a missing object/source dependency.
- The `CONFIG_DRM_AMD_DC_FP` guard means none of these HUBP objects are included when floating-point DC support is disabled; code expecting them must share the same configuration assumptions.
- Adding a new generation requires both the object variable and the `AMD_DISPLAY_FILES` append; omitting either silently excludes the implementation.

## Test/Build Signals
- Kernel or module builds with `CONFIG_DRM_AMD_DC_FP=y` should compile and link all listed HUBP objects.
- A missing object path, wrong `AMDDALPATH`, or stale generation directory produces build-system errors before runtime.
