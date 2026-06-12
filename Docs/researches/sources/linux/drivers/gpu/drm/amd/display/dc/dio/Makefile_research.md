# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dio/Makefile

## Purpose
This Makefile assembles DIO-related AMD Display objects across virtual and DCN generations.

## Important APIs/Data Structures
It defines object groups such as `DIO_VIRTUAL`, `DIO_DCN10`, `DIO_DCN20`, and later generation groups through DCN42. Each group is transformed into an `AMD_DAL_DIO_*` path list and appended to `AMD_DISPLAY_FILES`.

## Control Flow
Virtual DIO objects are always added. Most hardware DIO groups are guarded by `ifdef CONFIG_DRM_AMD_DC_FP`, so link/stream encoder objects for DCN10 and newer are included only when that floating-point display-core configuration is enabled.

## Dependencies
The file depends on the parent build defining `AMDDALPATH`, `AMD_DISPLAY_FILES`, and `CONFIG_DRM_AMD_DC_FP`. It assumes every listed object has a matching source file under its generation-specific DIO directory.

## Integration Points
This is the build integration point for virtual encoders, DCN10 link/stream/DIO control, DCN20 link/stream support, and newer DIO implementations outside this research subset.

## Risks
Build configuration changes can silently exclude hardware DIO code if `CONFIG_DRM_AMD_DC_FP` is unset. The file spans many generations, so object list drift can cause either missing symbols or unused code.

## Test/Build Signals
Expected build signals include virtual encoder objects in all builds and DCN10/DCN20 objects in display-core FP builds. Link failures around `dcn10_*` or `dcn20_*` functions often point back to this object inclusion layer.
