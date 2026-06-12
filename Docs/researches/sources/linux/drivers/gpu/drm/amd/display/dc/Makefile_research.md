# Research: sources/linux/drivers/gpu/drm/amd/display/dc/Makefile

## Purpose
This Makefile assembles the AMD Display Core component. It selects DC subdirectory libraries and top-level DC object files for inclusion in `AMD_DISPLAY_FILES`.

## Important APIs/Data Structures
Key variables are `DC_LIBS`, `AMD_DC`, `FILES`, `AMD_DISPLAY_FILES`, `AMDDALPATH`, and `FULL_AMD_DISPLAY_PATH`. The build data structure is a list of subcomponent Makefiles plus object files such as `dc_dmub_srv.o`, `dc_edid_parser.o`, and core DC objects.

## Control Flow
The file initializes base DC libraries, conditionally adds FP-dependent DCN/DML libraries under `CONFIG_DRM_AMD_DC_FP`, always adds DCE families and HDCP, optionally adds SI support, builds `AMD_DC` from selected subdirectories, includes those Makefiles, then appends local DC object paths to `AMD_DISPLAY_FILES`.

## Dependencies
It depends on Kbuild variables from the surrounding AMD display build, configuration symbols `CONFIG_DRM_AMD_DC_FP` and `CONFIG_DRM_AMD_DC_SI`, and each listed subdirectory Makefile existing at `$(FULL_AMD_DISPLAY_PATH)/dc/<lib>/Makefile`.

## Integration Points
This is the root aggregator for DC build content. Subcomponent Makefiles append their own objects into the same `AMD_DISPLAY_FILES` variable used by the broader amdgpu display build.

## Risks
Library ordering matters because included Makefiles may append objects or set flags. Missing a subdirectory or object excludes major display functionality. FP-gated DCN/DML objects must align with source files that require floating point and KCOV is disabled for the FP block.

## Test/Build Signals
Build signals are Kbuild resolving all included Makefiles and object paths. Config-sensitive builds should test FP enabled/disabled and SI enabled/disabled combinations.
