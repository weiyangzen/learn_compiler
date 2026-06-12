# Research: sources/linux/drivers/gpu/drm/amd/display/dc/sspl/Makefile

## Purpose
This Makefile adds the SSPL scaling library component to the AMD Display build. SSPL supplies scaler, filter, EASF, iSHARP, fixed-point, and custom-float support objects.

## Important APIs/Data Structures
- `SPL` lists the SSPL objects: `dc_spl.o`, `dc_spl_scl_filters.o`, `dc_spl_scl_easf_filters.o`, `dc_spl_isharp_filters.o`, `dc_spl_filters.o`, `spl_fixpt31_32.o`, and `spl_custom_float.o`.
- `AMD_DAL_SPL` prefixes the listed objects with `$(AMDDALPATH)/dc/sspl/`.
- `AMD_DISPLAY_FILES += $(AMD_DAL_SPL)` integrates those objects into the display driver build.

## Control Flow
The build fragment defines the object list, transforms it into full AMD display source paths, then appends the result to the global AMD display object list consumed by the parent build.

## Dependencies
It depends on the parent AMD display build system defining `AMDDALPATH` and `AMD_DISPLAY_FILES`. It assumes all listed SSPL source files exist and are compatible with the same build flags chosen by the parent makefiles.

## Integration Points
This file makes `spl_calculate_scaler_params()`, `spl_get_number_of_taps()`, filter tables, EASF helpers, iSHARP helpers, fixed-point math, and custom float conversion available to DC code that enables `dc->config.use_spl`.

## Risks
Object names must match actual source filenames; omissions can create unresolved symbols for scaler/filter helpers. Adding a new public SSPL helper requires the corresponding object to be listed here or linked indirectly by an existing object.

## Test/Build Signals
Successful build of all SSPL objects and final AMD display linkage are the main signals. Missing-object or unresolved-symbol errors indicate an incomplete `SPL` list.
