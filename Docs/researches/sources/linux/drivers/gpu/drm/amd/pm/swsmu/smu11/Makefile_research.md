# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/Makefile

## Purpose
This Makefile fragment lists the SMU11 manager objects that are included in the AMDGPU PowerPlay build. It gathers board-specific PPT implementations and the common SMU 11.0 support object under the `AMD_POWERPLAY_FILES` aggregate.

## Important APIs/Data Structures
- `SMU11_MGR`: object list containing `arcturus_ppt.o`, `navi10_ppt.o`, `sienna_cichlid_ppt.o`, `vangogh_ppt.o`, `cyan_skillfish_ppt.o`, and `smu_v11_0.o`.
- `AMD_SWSMU_SMU11MGR`: prefixes the object list with `$(AMD_SWSMU_PATH)/smu11/`.
- `AMD_POWERPLAY_FILES += $(AMD_SWSMU_SMU11MGR)`: contributes SMU11 objects to the driver build.

## Control Flow
There is no runtime control flow. Build control flow expands `SMU11_MGR`, prefixes each object path, then appends the result to the parent AMDGPU power-management object list.

## Dependencies
- Depends on parent Kbuild variables `AMD_SWSMU_PATH` and `AMD_POWERPLAY_FILES`.
- Depends on each listed `.c` file existing and compiling into the matching `.o`.

## Integration Points
- Builds `arcturus_ppt.c` and `cyan_skillfish_ppt.c` from this subset.
- Includes other SMU11 PPT implementations that share `smu_v11_0.o`.
- The resulting objects link into AMDGPU's PowerPlay/SWSMU subsystem.

## Risks
- Adding a new SMU11 board file without updating this list leaves it unbuilt.
- Removing or renaming a listed file breaks the AMDGPU build.
- Ordering is mostly declarative, but missing the common `smu_v11_0.o` would break shared helper references from board PPT objects.

## Test/Build Signals
- Kernel/Kbuild compilation is the primary signal.
- Undefined references or missing object errors point to mismatches between this object list and source/prototype changes.
