# Research: sources/llvm-project/bolt/lib/CMakeLists.txt

## Purpose

`bolt/lib/CMakeLists.txt` is the top-level CMake entry for BOLT library subdirectories. It propagates an install-library-directory compile definition and adds each library component directory to the build.

## Important APIs and Data Structures

- `add_compile_definitions(CMAKE_INSTALL_FULL_LIBDIR="${CMAKE_INSTALL_FULL_LIBDIR}")` exposes the configured install library directory to C++ code.
- `add_subdirectory()` includes `Core`, `Passes`, `Profile`, `Rewrite`, `RuntimeLibs`, `Target`, and `Utils`.

## Control Flow

CMake processes this file while configuring the BOLT library tree. The compile definition is applied to targets in scope, then each subdirectory contributes its own targets, sources, options, and dependencies.

## Dependencies

The file depends on the parent CMake project defining `CMAKE_INSTALL_FULL_LIBDIR` and on all listed subdirectories containing valid `CMakeLists.txt` files.

## Integration Points

Runtime-library path resolution in `RuntimeLibrary` can use the install libdir definition. The subdirectories correspond to the major code areas covered by BOLT: core binary model, optimization passes, profile support, rewrite pipeline, runtime libraries, target-specific code, and shared utilities.

## Risks

If `CMAKE_INSTALL_FULL_LIBDIR` is unset or malformed, runtime library lookup code can receive an incorrect path. Removing or renaming a subdirectory here drops an entire component from the build. Adding new library areas requires explicit `add_subdirectory()` registration.

## Test and Build Signals

Build signals include CMake configuration succeeding, all listed subdirectories being processed, and compile commands containing the install-libdir definition. Runtime signals include BOLT finding installed runtime libraries when invoked from an installed tree.
