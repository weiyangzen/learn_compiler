# Research: sources/linux/drivers/gpu/drm/amd/display/dc/optc/Makefile

## Purpose
This Makefile adds AMD Display Core Output Timing Controller generation implementations to the display driver build. It conditionally includes OPTC object files for DCN10, DCN20, DCN201, DCN30, DCN301, DCN31, DCN314, DCN32, DCN35, DCN401, and DCN42.

## Important APIs/Data Structures
- Variables such as `OPTC_DCN10`, `OPTC_DCN20`, `OPTC_DCN201`, and later generation equivalents define object names.
- `AMD_DAL_OPTC_*` variables prefix each object with `$(AMDDALPATH)/dc/optc/<generation>/`.
- `AMD_DISPLAY_FILES` is the aggregate parent build variable appended with every enabled OPTC generation object.

## Control Flow
The Makefile is guarded by `ifdef CONFIG_DRM_AMD_DC_FP`. When the symbol is set, it appends all listed generation-specific OPTC objects to `AMD_DISPLAY_FILES`; when unset, this file contributes no OPTC objects.

## Dependencies
It depends on parent Kbuild variables `AMDDALPATH` and `AMD_DISPLAY_FILES`, Kconfig symbol `CONFIG_DRM_AMD_DC_FP`, and the existence of the referenced generation source files.

## Integration Points
The file connects timing-generator implementations to the AMD display build. Resource factories and hardware-generation code can only link to generation constructors if the corresponding object is included here.

## Risks
The file includes more generations than this work item covers; missing source files or stale generation entries would fail compilation. Since all entries are inside the FP guard, non-FP builds omit these implementations. The repeated separator blocks are harmless but can make accidental omission harder to spot.

## Test/Build Signals
Successful AMDGPU build with `CONFIG_DRM_AMD_DC_FP=y` is the main signal. Link failures around `dcn*_timing_generator_init` usually indicate a missing or incorrect object entry.
