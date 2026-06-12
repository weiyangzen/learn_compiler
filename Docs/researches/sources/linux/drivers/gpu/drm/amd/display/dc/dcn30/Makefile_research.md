# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn30/Makefile

## Purpose
This makefile fragment registers DCN3.0 display objects for the AMD display build.

## Important APIs/Data Structures
Variables are `DCN30`, `AMD_DAL_DCN30`, and `AMD_DISPLAY_FILES`. The object list contains `dcn30_vpg.o`, `dcn30_afmt.o`, `dcn30_cm_common.o`, and `dcn30_mmhubbub.o`.

## Control Flow
There is no runtime control flow. The listed objects are prefixed with `$(AMDDALPATH)/dc/dcn30/` and appended to the global display object list.

## Dependencies
The fragment depends on parent make variables and on source files for VPG, AFMT, color management, and MMHUBBUB writeback support.

## Integration Points
It integrates DCN30 audio formatter, color-management helpers, writeback memory hub block, and VPG support into the AMD display build.

## Risks
`dcn30_vpg.o` is included here but not part of this work item's source list, so any research in this subset should not infer its behavior. Missing any object can remove required DCN30 functionality.

## Test/Build Signals
A successful build should compile and link all listed DCN30 objects. Link errors around AFMT, CM, or MMHUBBUB constructors indicate build-list or dependency drift.
