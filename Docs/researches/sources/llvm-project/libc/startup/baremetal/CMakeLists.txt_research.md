# Research: sources/llvm-project/libc/startup/baremetal/CMakeLists.txt

## Purpose
Defines startup build targets for `sources/llvm-project/libc/startup/baremetal`.

## Important APIs/Data Structures
CMake commands/targets observed: `add_subdirectory(${LIBC_TARGET_ARCHITECTURE}`, `add_custom_target(libc-startup`.

## Control Flow
CMake creates helper functions or target aliases, selects architecture/OS subdirectories, and wires startup object dependencies into the `libc-startup` custom target.

## Dependencies
No C/C++ includes; dependencies are CMake target references inside this file.

## Integration Points
Consumed by the libc build when constructing crt/start objects for the selected target OS and architecture.

## Risks
Startup target names and dependency lists must line up with platform sources; mistakes cause missing crt objects or wrong architecture startup code.

## Test/Build Signals
Signals are successful CMake configure and build of `libc-startup` for the selected target.
