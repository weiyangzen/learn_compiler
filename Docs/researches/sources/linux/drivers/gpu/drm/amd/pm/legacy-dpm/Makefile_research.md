# Research: sources/linux/drivers/gpu/drm/amd/pm/legacy-dpm/Makefile

## Purpose

This Makefile fragment contributes legacy AMDGPU DPM objects to the broader PM/PowerPlay build. It collects the common legacy DPM manager object and conditionally adds SI and CIK-era DPM/SMC objects based on kernel configuration.

## Important APIs And Data Structures

The important build variables are `AMD_LEGACYDPM_PATH`, `LEGACYDPM_MGR-y`, `LEGACYDPM_MGR-$(CONFIG_DRM_AMDGPU_CIK)`, `LEGACYDPM_MGR-$(CONFIG_DRM_AMDGPU_SI)`, `AMD_LEGACYDPM_POWER`, and `AMD_POWERPLAY_FILES`.

`LEGACYDPM_MGR-y` always includes `legacy_dpm.o`. When `CONFIG_DRM_AMDGPU_CIK` is enabled it adds `kv_dpm.o` and `kv_smc.o`. When `CONFIG_DRM_AMDGPU_SI` is enabled it adds `si_dpm.o` and `si_smc.o`. `AMD_LEGACYDPM_POWER` prefixes those object names with `../pm/legacy-dpm`, and `AMD_POWERPLAY_FILES` receives the resulting list.

## Control Flow

Build control is declarative. Kbuild expands the `LEGACYDPM_MGR-*` variables according to configuration symbols, constructs full object paths with `addprefix`, and appends them to the shared AMD PowerPlay object list. Runtime control flow is not defined in this file.

## Dependencies

This fragment depends on the parent AMDGPU PM build including it in a context where `AMD_POWERPLAY_FILES` is meaningful. It also depends on `CONFIG_DRM_AMDGPU_CIK` and `CONFIG_DRM_AMDGPU_SI` configuration symbols and on the object-producing source files in the same legacy-DPM directory.

## Integration Points

The integration point is the `AMD_POWERPLAY_FILES` aggregate. By appending legacy-DPM objects there, this Makefile makes SI/CIK/KV legacy PM code part of the AMDGPU PM build when those ASIC families are configured.

## Risks

Path changes are risky because object names are prefixed manually with `AMD_LEGACYDPM_PATH`. If the directory layout or parent include location changes, objects may stop resolving. Configuration mistakes can omit required legacy objects or compile unsupported code for builds that intentionally disable SI or CIK support.

Because `legacy_dpm.o` is unconditional within this fragment, parent build logic must include the fragment only when legacy DPM support belongs in the build. Missing SMC companion objects for SI or CIK would likely produce unresolved symbols or incomplete PM behavior.

## Test And Build Signals

Build signals should be checked with `CONFIG_DRM_AMDGPU_SI=y/m/n` and `CONFIG_DRM_AMDGPU_CIK=y/m/n` combinations. Expected object lists are: common `legacy_dpm.o` always, `kv_dpm.o kv_smc.o` only with CIK, and `si_dpm.o si_smc.o` only with SI. Link errors involving legacy DPM or SMC symbols are the main signal that this fragment or its parent aggregation is wrong.
