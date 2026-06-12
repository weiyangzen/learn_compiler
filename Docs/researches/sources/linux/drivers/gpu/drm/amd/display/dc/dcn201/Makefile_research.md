# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn201/Makefile

## Purpose
This makefile fragment registers DCN2.0.1-specific display objects for the AMD display build.

## Important APIs/Data Structures
The key variables are `DCN201`, `AMD_DAL_DCN201`, and `AMD_DISPLAY_FILES`. The object list contains `dcn201_mpc.o`, `dcn201_opp.o`, and `dcn201_link_encoder.o`.

## Control Flow
There is no runtime control flow. The object list is prefixed with `$(AMDDALPATH)/dc/dcn201/` and appended to the global AMD display object list.

## Dependencies
The fragment depends on parent make variables and on DCN20 base files that the DCN201 source files reuse through headers and inherited helper functions.

## Integration Points
It brings DCN201 MPC, OPP, and link encoder specialization into the driver build.

## Risks
Omitting this fragment or any listed object can leave DCN201 resource construction with unresolved symbols or fallback behavior that does not match hardware.

## Test/Build Signals
The build should compile all three objects and link them with DCN20 common support. Symbol errors around `dcn201_*_construct` identify integration problems.
