# Research: sources/llvm-project/compiler-rt/tools/CMakeLists.txt

## Purpose
Adds compiler-rt GWP-ASan tools to the build.

## Important APIs/Data Structures
Uses the single CMake command `add_subdirectory(gwp_asan)`.

## Control Flow
CMake enters the `gwp_asan` subdirectory and delegates target creation there.

## Dependencies
Depends on a valid relative `gwp_asan` directory.

## Integration Points
Connects top-level compiler-rt tools configuration to the GWP-ASan fuzzer targets.

## Risks
Renaming or removing the subdirectory silently drops nested tools from this part of the build.

## Test/Build Signals
CMake configure should visit `tools/gwp_asan/CMakeLists.txt`.
