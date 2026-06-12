# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dwb/Makefile

## Purpose
This Makefile adds Display Writeback Block objects to `AMD_DISPLAY_FILES` for FP-enabled AMD Display Core builds.

## Important APIs/Data Structures
It defines object groups `DWB_DCN30` (`dcn30_dwb.o`, `dcn30_dwb_cm.o`) and `DWB_DCN35` (`dcn35_dwb.o`), then expands them through `AMDDALPATH` into `AMD_DAL_DWB_DCN30` and `AMD_DAL_DWB_DCN35`.

## Control Flow
The entire file is guarded by `ifdef CONFIG_DRM_AMD_DC_FP`. If enabled, DCN30 and DCN35 DWB object paths are appended to `AMD_DISPLAY_FILES`; otherwise no DWB objects from this directory are added.

## Dependencies
It depends on the parent AMD display build system providing `AMDDALPATH`, `AMD_DISPLAY_FILES`, and `CONFIG_DRM_AMD_DC_FP`.

## Integration Points
The listed objects provide DWB register programming and color-management support to the larger AMD display driver build.

## Risks
Because the directory is FP-gated, code that references DWB symbols must also be conditionally built or linked only in FP-capable configurations. Adding a new DWB source requires updating this list.

## Test/Build Signals
Build with and without `CONFIG_DRM_AMD_DC_FP`. FP-enabled builds should link `dcn30_dwb`, `dcn30_dwb_cm`, and `dcn35_dwb`; FP-disabled builds should not reference their symbols.
