# Research: sources/llvm-project/libcxx/src/CMakeLists.txt

## Purpose
Defines the libc++ source list and build targets for shared/static/object libraries, with source inclusion controlled by feature options such as threads, localization, filesystem, random_device, and new/delete definitions.

## Important APIs/Data Structures
CMake variables and targets: `LIBCXX_SOURCES`, `cxx_shared`, `cxx_static`, `cxx_experimental`, object library wiring, ABI-library links, linker-script generation, sanitizer handling, and install/export properties.

## Control Flow
The file starts with the baseline source list, appends conditional sources for enabled facilities and platforms, splits compile/link flags, creates the shared target, wires ABI/unwind/sanitizer/platform behavior, then creates static/object/experimental targets and install rules later in the file.

## Dependencies
Depends on CMake cache/options including `LIBCXX_ENABLE_THREADS`, `LIBCXX_ENABLE_LOCALIZATION`, `LIBCXX_ENABLE_FILESYSTEM`, `LIBCXX_ENABLE_RANDOM_DEVICE`, platform variables, ABI target availability, and `FindLibcCommonUtils`. Notable gates/macros include `LIBCXX_ABI_VERSION`, `LIBCXX_BUILTINS_LIBRARY`, `LIBCXX_COMPILE_FLAGS`, `LIBCXX_CXX_ABI`, `LIBCXX_DLL_NAME`, `LIBCXX_ENABLE_ABI_LINKER_SCRIPT`, `LIBCXX_ENABLE_FILESYSTEM`, `LIBCXX_ENABLE_LOCALIZATION`, `LIBCXX_ENABLE_NEW_DELETE_DEFINITIONS`, `LIBCXX_ENABLE_RANDOM_DEVICE`.

## Integration Points
This is the authoritative build integration point for many listed `.cpp` files: leaving a source out here means it is not compiled into libc++ for the relevant configuration.

## Risks
Conditional source membership is easy to break across platforms; ABI/static-link choices can change exported symbols; filesystem and sanitizer handling has special compiler-rt constraints.

## Test/Build Signals
Configure/build signals come from CMake target generation, source existence, link success for `cxx_shared`/`cxx_static`, and option-matrix builds for threads, localization, filesystem, and platform variants.
