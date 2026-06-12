# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/Makefile

## Purpose

This Makefile assembles the legacy PowerPlay component into the AMDGPU power-management build. It includes the `smumgr` and `hwmgr` subcomponent Makefiles, adds `amd_powerplay.o`, and appends all PowerPlay objects to `AMD_POWERPLAY_FILES`.

## Important APIs/data structures

- `AMD_PP_PATH = ../pm/powerplay` defines the path prefix used when building object paths.
- `PP_LIBS = smumgr hwmgr` declares the subdirectories included in this build slice.
- `AMD_POWERPLAY` expands to the subcomponent Makefiles under `$(FULL_AMD_PATH)/pm/powerplay/`.
- `POWER_MGR-y = amd_powerplay.o` adds the top-level PowerPlay integration object.
- `AMD_POWERPLAY_FILES += $(AMD_PP_POWER)` contributes the object list to the broader AMDGPU build.

## Control flow

Kbuild evaluates the path variables, includes `smumgr/Makefile` and `hwmgr/Makefile`, prefixes `amd_powerplay.o` with `$(AMD_PP_PATH)`, and appends it after the subcomponent object lists have had a chance to update `AMD_POWERPLAY_FILES`.

## Dependencies

This Makefile depends on parent AMDGPU Kbuild variables such as `FULL_AMD_PATH` and on the included `smumgr` and `hwmgr` Makefiles. It assumes all object names are consumed later by the AMDGPU module build rules.

## Integration points

It is the build integration point for `amd_powerplay.c` and the PowerPlay subdirectories. Without this file, the PowerPlay IP block, SMU manager backends, and hardware manager backends would not be linked into the AMDGPU driver through this legacy build path.

## Risks

Incorrect path prefixes or missing included Makefiles would silently omit required objects or fail Kbuild evaluation. Object ordering can matter when variables are accumulated across included Makefiles, so adding new subcomponents should preserve the existing `AMD_POWERPLAY_FILES` contract.

## Test/build signals

The main signal is an AMDGPU kernel/module build that compiles and links `amd_powerplay.o` plus all `smumgr` and `hwmgr` objects. Missing-symbol link failures or absent PowerPlay IP registration would indicate build-list issues.
