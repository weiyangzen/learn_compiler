# Research: sources/llvm-project/libc/benchmarks/gpu/src/CMakeLists.txt

## Purpose
This CMake file adds the GPU benchmark source subdirectories.

## Important APIs/Data Structures
It calls `add_subdirectory(ctype)` and `add_subdirectory(math)`.

## Control Flow
When the parent GPU benchmark CMake reaches this directory, configuration descends into ctype and math benchmark definitions.

## Dependencies
It depends on the parent directory having already defined `add_benchmark()` and framework targets consumed by child CMake files.

## Integration Points
The file is the routing point from the GPU benchmark framework into concrete benchmark suites.

## Risks
There is no conditional gating here; unsupported child targets must be handled inside child CMake files or parent target configuration.

## Test/Build Signals
CMake generation should create both GPU ctype and math benchmark suites.
