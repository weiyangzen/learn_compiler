# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu15/Makefile

## Purpose

This Makefile fragment registers the SMU 15 manager objects with the AMDGPU powerplay build. It defines the local SMU15 object list and appends the fully qualified paths to `AMD_POWERPLAY_FILES`, making the common SMU 15 code and both SMU 15.0.0 and SMU 15.0.8 PPT implementations part of the driver build.

## Important APIs and Data Structures

The important build variables are `SMU15_MGR`, `AMD_SWSMU_SMU15MGR`, `AMD_SWSMU_PATH`, and `AMD_POWERPLAY_FILES`. `SMU15_MGR` lists `smu_v15_0.o`, `smu_v15_0_0_ppt.o`, and `smu_v15_0_8_ppt.o`. `AMD_SWSMU_SMU15MGR` prefixes those object names with `$(AMD_SWSMU_PATH)/smu15/`. `AMD_POWERPLAY_FILES += $(AMD_SWSMU_SMU15MGR)` contributes them to the parent AMDGPU build.

## Control Flow

Kbuild includes this fragment from the larger AMDGPU power-management build. Variable expansion converts the relative SMU15 object names into source-tree paths, and the parent make logic uses `AMD_POWERPLAY_FILES` to compile and link the listed objects.

## Dependencies

The fragment depends on the parent build defining `AMD_SWSMU_PATH` and consuming `AMD_POWERPLAY_FILES`. It also depends on the listed source files existing in the `smu15` directory and on their generated firmware-interface headers being reachable through the broader AMDGPU include paths.

## Integration Points

This is the build-system integration point for `smu_v15_0.c`, `smu_v15_0_0_ppt.c`, and `smu_v15_0_8_ppt.c`. Without this fragment, selectors could reference registration functions or common SMU 15 helpers but fail at link time, or the SMU15 support could be omitted from the built driver.

## Risks

The file is simple but high leverage: omitting an object or misspelling a path can create unresolved symbols or silently remove device support. Adding a new SMU 15 PPT implementation requires updating this list; otherwise the new implementation may compile only in isolated tests but not in the integrated AMDGPU build.

## Test and Build Signals

The key signal is that the AMDGPU driver build includes all three SMU15 objects and links without missing SMU15 symbols. A targeted build should show compilation of `smu_v15_0.o`, `smu_v15_0_0_ppt.o`, and `smu_v15_0_8_ppt.o` when the parent AMD powerplay files are built.
