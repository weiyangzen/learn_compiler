# Research: sources/llvm-project/libc/benchmarks/gpu/timing/CMakeLists.txt

## Purpose
This CMake file defines the aggregate GPU timing header library and includes architecture-specific timing subdirectories.

## Important APIs/Data Structures
It iterates over `nvptx` and `amdgpu`, appends their timing header targets, and calls `add_header_library(timing HDRS timing.h DEPENDS ...)`.

## Control Flow
Configuration first adds each architecture subdirectory, collects fully qualified target names, then creates a public `timing` header target depending on both architecture-specific timing libraries.

## Dependencies
It depends on child CMake files for `nvptx_timing` and `amdgpu_timing`, plus libc header-library CMake helpers.

## Integration Points
The GPU benchmark framework depends on this aggregate timing target so source code can include `benchmarks/gpu/timing/timing.h` and get the proper architecture implementation.

## Risks
Both architecture timing subdirectories are always added, so their headers and dependencies must remain buildable even when only one architecture is selected.

## Test/Build Signals
CMake generation should produce `libc.benchmarks.gpu.timing.timing` and its architecture-specific dependencies.
