# Research: sources/linux/drivers/gpu/drm/amd/display/Makefile

## Purpose

This Makefile coordinates the AMD Display Abstraction Layer build. It sets include paths for display core, hardware blocks, modules, and DMUB, defines a timing-sync feature flag, lists display sublibraries, includes their Makefiles, and accumulates display objects into the AMDGPU build.

## Important APIs and Data Structures

- `AMDDALPATH = $(RELATIVE_AMD_DISPLAY_PATH)` is the relative object path prefix used by included sub-Makefiles.
- `subdir-ccflags-y` adds include directories for DC internals, clock manager, hardware sequencing, resource management, DSC, OPTC, DPP, HUBBUB, DCCG, HUBP, DIO, DWB, HPO, MMHUBBUB, MPC, OPP, PG, SoC/IP translator, display modules, HDCP, and DMUB.
- `subdir-ccflags-y += -DBUILD_FEATURE_TIMING_SYNC=0` disables an incomplete timing sync feature at compile time.
- `DAL_LIBS` lists subcomponents: `amdgpu_dm`, `dc`, freesync, color, info_packet, power, dmub/src, and hdcp.
- `AMD_DAL` expands those subcomponents to their Makefile paths and includes them.

## Control Flow

Kbuild reads this file, applies include flags to the display subtree, constructs the list of sub-Makefiles from `DAL_LIBS`, and includes each one. Those included Makefiles append object paths to variables such as `AMD_DISPLAY_FILES` that the parent AMDGPU build consumes.

## Dependencies

The Makefile depends on parent variables `RELATIVE_AMD_DISPLAY_PATH` and `FULL_AMD_DISPLAY_PATH`. It assumes every `DAL_LIBS` entry has a Makefile and that included sub-Makefiles share the same variables. Display source compilation depends on the include paths established here.

## Integration Points

This is the aggregation point between AMDGPU's top-level build and display subcomponents. `amdgpu_dm/Makefile` contributes Display Manager objects, while DC, modules, and DMUB Makefiles contribute lower-level display implementation objects.

## Risks

Missing or incorrect include paths can break many display sources because the subcomponents include each other's internal headers. Because sub-Makefiles are included unconditionally from `DAL_LIBS`, config gating must happen inside those Makefiles or in their object lists. The timing-sync macro is hardcoded to off and must be updated if the feature becomes complete.

## Test and Build Signals

Build signals include successful inclusion of all listed sub-Makefiles, populated `AMD_DISPLAY_FILES`, and successful compilation with DC and module headers found. Configuration tests should cover display builds with and without `CONFIG_DRM_AMD_DC` to ensure downstream Makefiles gate objects correctly.
