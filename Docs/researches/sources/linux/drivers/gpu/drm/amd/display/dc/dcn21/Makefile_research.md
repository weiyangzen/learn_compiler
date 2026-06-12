# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn21/Makefile

## Purpose
This makefile fragment registers the DCN2.1 link encoder object in the AMD display build.

## Important APIs/Data Structures
The variables are `DCN21`, `AMD_DAL_DCN21`, and `AMD_DISPLAY_FILES`. `DCN21` contains `dcn21_link_encoder.o`.

## Control Flow
There is no runtime flow. The object is prefixed with `$(AMDDALPATH)/dc/dcn21/` and appended to the global AMD display object list.

## Dependencies
The fragment depends on the parent make system and on DCN20/DCN10 link encoder support used by the DCN21 object.

## Integration Points
It integrates DCN21-specific PHY acquisition and link encoder construction into the driver build.

## Risks
If this object is not included, DCN21 resource code cannot use `dcn21_link_encoder_construct()` or the specialized DP output path.

## Test/Build Signals
Successful compilation and linking of `dcn21_link_encoder.o` is the primary signal. Link errors for `dcn21_link_encoder_*` functions point to build integration problems.
