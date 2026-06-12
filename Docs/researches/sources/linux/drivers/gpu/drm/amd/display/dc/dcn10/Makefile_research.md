# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn10/Makefile

## Purpose
This makefile fragment registers the DCN1.0 shared object files that are built into the AMD display driver.

## Important APIs/Data Structures
The key variables are `DCN10`, `AMD_DAL_DCN10`, and `AMD_DISPLAY_FILES`. `DCN10` lists `dcn10_ipp.o`, `dcn10_hw_sequencer_debug.o`, and `dcn10_cm_common.o`.

## Control Flow
There is no runtime control flow. Build flow expands the object list with `$(AMDDALPATH)/dc/dcn10/` and appends those paths to `AMD_DISPLAY_FILES`.

## Dependencies
The fragment depends on the parent build system defining `AMDDALPATH` and consuming `AMD_DISPLAY_FILES`. The listed objects depend on their own C sources and headers.

## Integration Points
This file integrates DCN10 IPP construction, hardware sequencer debug capture, and color-management common helpers into the broader AMD display build.

## Risks
Objects omitted here are not linked even if source files exist. Adding an object with unresolved symbols or a wrong path breaks the driver build. The list intentionally excludes `dcn10_dwb.o` in this subset, so writeback inclusion must come from another build path if used.

## Test/Build Signals
The primary signal is a successful kernel or module build with the three listed objects compiled and linked. Incremental build output should show these object paths under the AMD display file list.
