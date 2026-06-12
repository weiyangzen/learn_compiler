# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/Makefile

## Purpose

This make fragment wires the AMD Display Core DML2 and DML21 sources into the kernel build. It defines include paths for the DML2 tree, assigns floating-point or non-floating-point compiler flags on a per-object basis, adjusts frame-size warning limits for selected heavy calculation objects, and appends the resulting object lists to `AMD_DISPLAY_FILES`.

## Important APIs/Data Structures

- `dml2_ccflags` is set to `$(CC_FLAGS_FPU)` and is the default flag set for DML2 `.c` files that may use floating-point operations.
- `dml2_rcflags` is set to `$(CC_FLAGS_NO_FPU)` and is removed from most DML2 objects, while it is explicitly applied to wrapper objects that should avoid FPU code.
- `frame_warn_limit` and `frame_warn_flag` are local make variables used to relax or apply `-Wframe-larger-than=` depending on sanitizer, compiler, and compile-test configuration.
- `DML2_ABS_PATH`, `DML2_C_FILES`, and `DML2_RELATIVE_O_FILES` form a discovery pipeline that finds all `.c` files under `dc/dml2_0` and converts them into kernel object paths.
- `DML2` is the manually curated object list for the top-level DML2 implementation.
- `DML21` is the manually curated object list for the nested DML21 implementation.
- `AMD_DAL_DML2` and `AMD_DAL_DML21` prefix the DML2 object names with their kernel build-relative directories before appending them to `AMD_DISPLAY_FILES`.

## Control Flow

The file first initializes the FPU and non-FPU flag variables. If `CONFIG_FRAME_WARN` is nonzero, it chooses a stack-frame warning limit: sanitizer builds get larger thresholds, Clang compile-test sanitizer builds get the largest threshold, and non-sanitizer builds use a smaller threshold. If the configured frame warning threshold is below the selected local limit, `frame_warn_flag` is set to `-Wframe-larger-than=$(frame_warn_limit)`.

The next block adds DML2 and DML21 include directories through `subdir-ccflags-y`. It then computes every `.c` file under `$(FULL_AMD_DISPLAY_PATH)/dc/dml2_0`, converts each source path to a corresponding `.o` path under `dc/dml2_0`, and uses `foreach` plus `eval` to apply `$(dml2_ccflags)` and remove `$(dml2_rcflags)` for each discovered object.

After the broad default pass, the file overrides flags for selected objects. Heavy calculation files keep FPU flags and gain the optional frame warning flag. `dml2_wrapper.o` and `dml21_wrapper.o` are assigned non-FPU flags and have FPU flags removed, separating wrapper code from FPU-enabled DML calculation code.

Finally, the curated `DML2` and `DML21` object lists are expanded into `AMD_DAL_DML2` and `AMD_DAL_DML21`, then appended to `AMD_DISPLAY_FILES` for the wider AMD display build.

## Dependencies

This file depends on the surrounding AMD display kernel make environment for `FULL_AMD_DISPLAY_PATH`, `AMDDALPATH`, `AMD_DISPLAY_FILES`, `CC_FLAGS_FPU`, `CC_FLAGS_NO_FPU`, `CONFIG_FRAME_WARN`, `CONFIG_KASAN`, `CONFIG_KCSAN`, `CONFIG_CC_IS_CLANG`, `CONFIG_COMPILE_TEST`, and the `test-lt` make function. It also depends on the host `find` utility to discover `.c` files under the DML2 directory.

The object lists reference top-level DML2 sources such as `display_mode_core.o`, `dml2_wrapper.o`, and `dml_display_rq_dlg_calc.o`, plus DML21 subdirectory sources under `src/dml2_top`, `src/dml2_core`, `src/dml2_dpmm`, `src/dml2_mcg`, `src/dml2_pmo`, and `src/dml2_standalone_libraries`.

## Integration Points

The main integration point is `AMD_DISPLAY_FILES`, which is the accumulator consumed by the broader AMD display build. The `subdir-ccflags-y` assignments expose DML2 and DML21 headers to all compilation units in this subdirectory context. Per-object `CFLAGS_$(AMDDALPATH)/...` and `CFLAGS_REMOVE_$(AMDDALPATH)/...` integrate with kbuild's file-specific flag mechanism to control FPU usage and stack-frame warnings.

The wrapper objects are an explicit boundary between non-FPU kernel-facing code and FPU-enabled calculation code. This is important because kernel FPU usage is usually tightly controlled, and the makefile encodes that distinction directly in object-specific flags.

## Risks

The broad `find`-based flag assignment can affect any new `.c` file added below `dc/dml2_0`, even if that file is not included in the curated `DML2` or `DML21` object lists. This keeps flag policy broad, but it can also hide mismatches between discovered files and actually built files.

The manual object lists must stay synchronized with source additions, deletions, and renames. A missing object means code will not be built even though it receives default flag assignments; a stale object will break the build.

The FPU/non-FPU split is fragile around wrapper files. If wrapper code starts using code paths that need FPU flags, or if calculation code is accidentally moved into a wrapper object, the current flag overrides can cause compile failures or unsafe kernel FPU behavior.

The frame warning logic depends on `test-lt` and multiple configuration variables from the parent build. Incorrect thresholds may either mask stack growth in calculation code or produce noisy warnings in sanitizer and compile-test configurations.

## Test/Build Signals

The strongest build signal is a successful AMD display kernel build that includes `dc/dml2_0` and confirms all objects listed in `DML2` and `DML21` exist and compile. Builds should cover at least normal, sanitizer-enabled, and Clang compile-test configurations because those paths select different `frame_warn_limit` values.

Useful failure signals include missing-object errors for entries in `DML2` or `DML21`, compile errors caused by absent include paths, FPU flag mismatches on wrapper or calculation files, and `-Wframe-larger-than=` diagnostics on `display_mode_core.o`, `dml2_core_dcn4_calcs.o`, or `dml2_core_utils.o`.
