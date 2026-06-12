# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce120/Makefile

## Purpose
This Makefile fragment adds the DCE120 timing-generator object to the AMD display build.

## Important APIs and Data Structures
- Sets `CFLAGS_$(AMDDALPATH)/dc/dce120/dce120_resource.o = -Wno-override-init`.
- Defines `DCE120 = dce120_timing_generator.o`.
- Builds `AMD_DAL_DCE120` from the DCE120 object list and appends it to `AMD_DISPLAY_FILES`.

## Control Flow
At build-system evaluation time, this fragment contributes the DCE120 timing-generator object to the global AMD display object list. It has no runtime behavior.

## Dependencies
- Requires parent make context variables `AMDDALPATH` and `AMD_DISPLAY_FILES`.
- Assumes `dce120_timing_generator.c` is the DCE120 controller object in this directory.

## Integration Points
- Pulls the DCE120 timing generator into the AMD DC build.
- Warning suppression applies to DCE120 resource initialization code outside this scoped file list.

## Risks
- Any symbol mismatch between DCE120 timing generator and shared DCE110 declarations will surface at compile/link time through this object.
- Narrow warning suppression may hide initializer issues in the generation's resource object.

## Test and Build Signals
- Build signal is `dce120_timing_generator.o` appearing in `AMD_DISPLAY_FILES`.
- No tests were run for this research pass.
