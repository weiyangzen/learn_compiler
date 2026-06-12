# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/Makefile

## Purpose

This Makefile defines the legacy PowerPlay hardware-manager object list. It groups common dispatch code, PP table processing, AtomBIOS helpers, chip-family hardware managers, thermal/powertune helpers, OverDrive support, SMU helpers, and BACO implementations into `AMD_POWERPLAY_FILES`.

## Important APIs/data structures

- `HARDWARE_MGR` is the authoritative object list for this subcomponent.
- `AMD_PP_HWMGR = $(addprefix $(AMD_PP_PATH)/hwmgr/,$(HARDWARE_MGR))` converts object names into source-tree-relative object paths.
- `AMD_POWERPLAY_FILES += $(AMD_PP_HWMGR)` contributes hardware-manager objects to the broader PowerPlay build.

## Control flow

Kbuild reads the object list, prefixes each object path, and appends the resulting list to `AMD_POWERPLAY_FILES` when included by the parent PowerPlay Makefile. There is no conditional logic in this file; all listed objects are part of this legacy build path.

## Dependencies

It depends on `AMD_PP_PATH` being defined by the including Makefile and on all listed source files being present. The object list references common hwmgr files, SMU7/8/9/10-era files, Vega-generation files, and chip-specific BACO files.

## Integration points

This file links `hardwaremanager.o`, `hwmgr.o`, `common_baco.o`, and the assigned CI/Fiji/Polaris BACO objects into the PowerPlay driver. It also ensures chip backends selected by `hwmgr_early_init()` are available at link time.

## Risks

Adding a backend in C without adding its object here would produce unresolved symbols or missing functionality. Removing objects can break `extern` function table references in `hwmgr.c`. Because the list is unconditional, compile errors in any listed legacy backend affect the whole PowerPlay build.

## Test/build signals

The key signal is successful AMDGPU module linking with all referenced hwmgr, smumgr, and BACO symbols resolved. Runtime coverage appears when `hwmgr_early_init()` can select each family backend and BACO-related callbacks resolve for supported ASICs.
