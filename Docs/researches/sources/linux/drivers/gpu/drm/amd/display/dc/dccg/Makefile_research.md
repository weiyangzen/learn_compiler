# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dccg/Makefile

## Purpose

`dc/dccg/Makefile` selects the Display Clock Generator source objects that are built into the AMD display driver. It maps DCN generation-specific DCCG implementation files into `AMD_DISPLAY_FILES` when floating-point DC support is enabled.

## Important APIs/Data Structures

- The whole object list is guarded by `ifdef CONFIG_DRM_AMD_DC_FP`.
- Per-generation object variables include `DCCG_DCN20`, `DCCG_DCN201`, `DCCG_DCN21`, `DCCG_DCN30`, `DCCG_DCN301`, `DCCG_DCN31`, `DCCG_DCN314`, `DCCG_DCN32`, `DCCG_DCN35`, `DCCG_DCN401`, and `DCCG_DCN42`.
- Each `AMD_DAL_DCCG_*` variable prefixes generation object names with `$(AMDDALPATH)/dc/dccg/<generation>/`.
- `AMD_DISPLAY_FILES += ...` registers the objects with the broader AMD display build.

## Control Flow

At build time, the makefile evaluates the FP configuration guard, defines one object list per DCCG generation, prefixes each list with its source directory, and appends the results to the global AMD display object list.

## Dependencies

The file depends on the parent build system defining `CONFIG_DRM_AMD_DC_FP`, `AMDDALPATH`, and `AMD_DISPLAY_FILES`. It assumes each listed generation directory provides the named `.c` file.

## Integration Points

This makefile integrates DCCG implementations into the AMDGPU display build. Resource construction code can call generation-specific `dccg*_create()` functions only if the corresponding object is compiled.

## Risks

- A new DCCG source can exist but not build if it is omitted from this file.
- The entire DCCG set is conditional on FP support; configuration changes may remove required objects.
- Path or variable typos surface as missing object files or unresolved generation-specific create functions.

## Test/Build Signals

Build signals are kernel or module builds with `CONFIG_DRM_AMD_DC_FP` enabled and disabled. Successful links should include DCCG objects for every supported generation referenced by resource construction code.
