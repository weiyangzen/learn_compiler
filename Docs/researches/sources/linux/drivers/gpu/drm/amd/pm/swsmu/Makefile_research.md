# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/Makefile

## Purpose
This Makefile composes the AMDGPU software SMU build inputs for the `pm/swsmu` subtree. It includes generation-specific SMU Makefiles and adds common SWSMU manager objects to the AMD PowerPlay file list.

## Important APIs/Data Structures
- `AMD_SWSMU_PATH = ../pm/swsmu` defines the relative path used when adding common objects.
- `SWSMU_LIBS = smu11 smu12 smu13 smu14 smu15` enumerates generation subdirectories.
- `AMD_SWSMU` expands each generation name into an included Makefile under `$(FULL_AMD_PATH)/pm/swsmu/`.
- `SWSMU_MGR` lists common objects: `amdgpu_smu.o` and `smu_cmn.o`.
- `AMD_POWERPLAY_FILES += $(AMD_SWSMU_POWER)` appends SWSMU objects to the broader AMD power-management build list.

## Control Flow
There is no runtime control flow. At build time, Kbuild evaluates this file, includes the per-generation SWSMU Makefiles, constructs object paths for common SWSMU manager code, and appends them to `AMD_POWERPLAY_FILES`.

## Dependencies
The file depends on the outer AMDGPU Makefile environment defining `FULL_AMD_PATH` and consuming `AMD_POWERPLAY_FILES`. It also depends on the existence and correctness of Makefiles in the `smu11` through `smu15` subdirectories.

## Integration Points
This is the bridge between the high-level AMD power-management build and the newer software-SMU implementation. Per-generation Makefiles contribute their own objects when included, while this file contributes common SWSMU manager objects shared across generations.

## Risks
Adding or removing SMU generations requires updating `SWSMU_LIBS`; otherwise generation-specific objects may be excluded or stale includes may break the build. The relative path in `AMD_SWSMU_PATH` must remain consistent with how the parent AMDGPU Makefile resolves object paths. Duplicate object additions can occur if another included file appends the same common objects.

## Test/Build Signals
Useful build coverage includes configurations selecting SMU11, SMU12, SMU13, SMU14, and SMU15 hardware paths. A successful AMDGPU build should show the common `amdgpu_smu.o` and `smu_cmn.o` objects plus the included generation-specific objects in the final power-management object list.
