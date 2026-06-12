# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn31/Makefile

## Purpose
This Makefile adds DCN31 display-core objects to the AMD Display build.

## Important APIs/Data Structures
The `DCN31` object list contains `dcn31_panel_cntl.o`, `dcn31_apg.o`, `dcn31_afmt.o`, and `dcn31_vpg.o`. `AMD_DAL_DCN31` prefixes the list with the DCN31 source directory, and `AMD_DISPLAY_FILES` receives the resulting object paths.

## Control Flow
The Makefile performs simple variable assignment and append operations. There is no conditional logic inside this file.

## Dependencies
It relies on the parent build setting `AMDDALPATH` and consuming `AMD_DISPLAY_FILES`. It assumes the four listed C files exist and compile with the shared AMD Display include environment.

## Integration Points
This file is the build-system bridge for DCN31 panel control, APG audio packet generator, AFMT audio formatter, and VPG packet generator code.

## Risks
Adding a new DCN31 source without updating this list will omit it from the build. Removing or renaming one of the listed files will break the display build when DCN31 objects are selected.

## Test/Build Signals
The expected build signal is that all four DCN31 objects are included in `AMD_DISPLAY_FILES` and link cleanly with common DC, DIO, and register-helper code.
