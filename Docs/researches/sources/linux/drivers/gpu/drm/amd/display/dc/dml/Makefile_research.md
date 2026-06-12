# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/Makefile

## Purpose
This Makefile defines how the Display Mode Library objects are compiled, especially which objects require floating-point compile flags and which no-FPU flags must be removed. It also assembles the `DML` object list under `CONFIG_DRM_AMD_DC_FP` and appends those objects to `AMD_DISPLAY_FILES`.

## Important APIs/data structures
- `dml_ccflags := $(CC_FLAGS_FPU)` and `dml_rcflags := $(CC_FLAGS_NO_FPU)` define the per-object floating-point flag policy.
- `frame_warn_limit` and `frame_warn_flag` adjust frame-size warning thresholds based on KASAN/KCSAN, compiler, and compile-test configuration.
- Many `CFLAGS_$(AMDDALPATH)/dc/dml/...` assignments apply FPU flags and sometimes frame warning flags to DML objects.
- Matching `CFLAGS_REMOVE_...` assignments remove no-FPU flags for those objects.
- `DML += ...` lists DML objects when `CONFIG_DRM_AMD_DC_FP` is enabled, and `AMD_DAL_DML` prefixes them with the AMD display path.

## Control flow
Make evaluates warning-threshold conditionals first, then records per-object CFLAGS and CFLAGS_REMOVE entries. If `CONFIG_DRM_AMD_DC_FP` is set, it builds the DML object list, prefixes paths, and appends them to `AMD_DISPLAY_FILES`.

## Dependencies
The file depends on kernel build variables such as `CONFIG_FRAME_WARN`, `CONFIG_KASAN`, `CONFIG_KCSAN`, `CONFIG_CC_IS_CLANG`, `CONFIG_COMPILE_TEST`, `CONFIG_DRM_AMD_DC_FP`, `AMDDALPATH`, `CC_FLAGS_FPU`, and `CC_FLAGS_NO_FPU`. It also depends on the listed DML source objects existing at their paths.

## Integration points
This Makefile connects DML C sources, generated bandwidth calculators, and ASIC-specific FPU modules into the AMD display build. It is the build-side integration point for `calcs/dcn_calc_auto.o` and `calcs/dcn_calc_math.o`.

## Risks
Missing a DML object from `CFLAGS_REMOVE` can compile floating-point code with no-FPU restrictions. Frame-warning thresholds are conditional and can hide or expose stack-frame issues depending on sanitizer/compiler settings. Duplicate `CFLAGS_REMOVE` assignments appear for some objects and should be handled carefully if refactoring.

## Test/build signals
The primary signal is successful kernel/driver build with `CONFIG_DRM_AMD_DC_FP=y`. Secondary signals include no unexpected frame-size warnings for DML VBA objects and correct inclusion of DML objects in `AMD_DISPLAY_FILES`.
