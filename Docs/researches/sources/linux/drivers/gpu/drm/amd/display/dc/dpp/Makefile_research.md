# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dpp/Makefile

## Purpose
This Makefile contributes AMD Display Core DPP object files to the kernel build. It selects DPP implementations by DCN generation when `CONFIG_DRM_AMD_DC_FP` is enabled.

## Important APIs and data structures
- `DPP_DCN10`, `DPP_DCN20`, `DPP_DCN201`, `DPP_DCN30`, `DPP_DCN32`, `DPP_DCN35`, `DPP_DCN401`, and `DPP_DCN42` list generation-specific object files.
- `AMD_DAL_DPP_DCN*` variables prefix those objects with `$(AMDDALPATH)/dc/dpp/<generation>/`.
- `AMD_DISPLAY_FILES += ...` appends each object group to the global AMD display build list.

## Control flow
The only build control flow is the `ifdef CONFIG_DRM_AMD_DC_FP` guard. When enabled, all listed DCN DPP generations are appended. When disabled, this file contributes no DPP objects.

## Dependencies
It depends on the outer AMD display build system defining `AMDDALPATH`, `AMD_DISPLAY_FILES`, and `CONFIG_DRM_AMD_DC_FP`. Each object listed must have a corresponding source file in the DPP subdirectories.

## Integration points
The top-level AMD display Makefiles include this file to assemble the display driver object list. The listed DPP objects implement color, scaler, cursor, and pixel-processing operations used by DC resource pools.

## Risks
- Missing an object in a generation list can produce link failures or incomplete function tables.
- The FP config guard means DPP code is tied to floating-point display support; config changes can exclude all DPP objects.
- New DCN generations must be added consistently with source directory names and object filenames.

## Test/build signals
The primary signal is kernel/module build success with `CONFIG_DRM_AMD_DC_FP=y`. Object inclusion can be confirmed from `AMD_DISPLAY_FILES` expansion or by link success for DPP constructor/function symbols.
