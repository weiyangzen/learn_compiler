# Research: sources/llvm-project/flang-rt/cmake/modules/AddFlangRT.cmake

## Purpose

`AddFlangRT.cmake` defines `add_flangrt_library`, the central helper for creating Flang runtime static, shared, and object libraries with consistent compile options, include paths, dependencies, aliases, install behavior, and aggregate target wiring.

## Important APIs/Data Structures

- Function options include `STATIC`, `SHARED`, `OBJECT`, `INSTALL_WITH_TOOLCHAIN`, `EXCLUDE_FROM_ALL`, and `LINK_TO_LLVM`.
- Multi-value arguments include `ADDITIONAL_HEADERS`, `INCLUDE_DIRECTORIES`, `LINK_LIBRARIES`, and `TARGET_PROPERTIES`.
- Derived target names include `${name}.static`, `${name}.shared`, `obj.${name}`, `${name}.default`, and a custom `${name}` build target.

## Control Flow

The function parses arguments, validates conflicting install/exclude options, decides target names and which variants to build, optionally creates an object library, creates static/shared libraries, wires libc/libc++ header and runtime provider targets, configures aliases and folder/output names, applies compiler options to avoid exceptions, RTTI, LTO, and unwanted STL dependencies, adds target-specific GPU/Darwin/CUDA flags, sets include directories, links LLVM Support when requested, installs toolchain libraries, applies target properties, and makes `flang-rt` depend on non-excluded library targets.

## Dependencies

It depends on variables from the top-level runtime configuration, provider interface targets from `HandleLibs.cmake`, optional `llvm-libc-common-utilities`, Threads, LLVM component mapping, and runtime source/binary directory variables.

## Integration Points

Runtime library subdirectories use this helper instead of raw `add_library`. It connects Flang runtime targets to the compiler resource directory through `RUNTIMES_OUTPUT_RESOURCE_LIB_DIR` and `RUNTIMES_INSTALL_RESOURCE_LIB_PATH`, and provides `.default` aliases for users that follow `BUILD_SHARED_LIBS`.

## Risks

Target naming and variant selection are subtle, especially when static and shared are both possible. Shared libraries force linker language C to avoid C++ runtime dependencies, which can expose missing C-level dependencies. Cross-target GPU and Darwin flags may need synchronized updates with compiler behavior.

## Test/Build Signals

Successful configuration should create the expected target variants, aliases, compile features, include paths, resource-directory outputs for installed toolchain libraries, and dependencies from the aggregate `flang-rt` target.
