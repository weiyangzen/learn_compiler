# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn20/Makefile

## Purpose
This makefile fragment registers the DCN2.0 objects that belong to the AMD display build.

## Important APIs/Data Structures
The build variables are `DCN20`, `AMD_DAL_DCN20`, and `AMD_DISPLAY_FILES`. `DCN20` lists `dcn20_vmid.o`, `dcn20_dwb.o`, and `dcn20_dwb_scl.o`.

## Control Flow
There is no runtime flow. The object list is prefixed with `$(AMDDALPATH)/dc/dcn20/` and appended to `AMD_DISPLAY_FILES`.

## Dependencies
The fragment depends on the parent AMD display make system and on the three listed sources compiling with the rest of DC.

## Integration Points
This file integrates DCN20 VMID setup, display writeback control, and writeback scaler coefficient programming into the driver build.

## Risks
Missing objects remove required DCN20 functionality from link output. Incorrect parent variable definitions or paths prevent the objects from being compiled.

## Test/Build Signals
A successful build should compile and link all three DCN20 object files. Link errors around VMID, DWB, or scaler symbols usually indicate this fragment or its consumers are inconsistent.
