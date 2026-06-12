# Research: sources/linux/drivers/gpu/drm/amd/display/modules/color/Makefile

## Purpose
Adds the color module object files to the AMD display build.

## Important APIs/data structures
Defines `MOD_COLOR = color_gamma.o color_table.o`, maps those into `AMD_DAL_MOD_COLOR` with `$(AMDDALPATH)/modules/color/`, and appends them to `AMD_DISPLAY_FILES`.

## Control flow
Kbuild includes this make fragment, expands the object list, prefixes paths, and contributes the resulting objects to the aggregate AMD display file list.

## Dependencies
Depends on the parent build defining `AMDDALPATH` and `AMD_DISPLAY_FILES`. The listed C files must compile with the surrounding AMD display include paths and config.

## Integration points
Connects `color_gamma.c` and `color_table.c` into the display driver build so transfer-function and precomputed color table support are linked into DC.

## Risks
Adding or removing color source files without updating this object list can silently omit code or leave stale references. The fragment has no conditional config guards, so both objects are expected for this module.

## Test/build signals
The main signal is successful kernel/module build with `color_gamma.o` and `color_table.o` present. Link errors would indicate missing exported functions declared by `color_gamma.h` or `color_table.h`.
