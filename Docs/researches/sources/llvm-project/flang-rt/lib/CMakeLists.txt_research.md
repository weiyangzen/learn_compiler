# Research: sources/llvm-project/flang-rt/lib/CMakeLists.txt

## Purpose

`lib/CMakeLists.txt` is the top-level library-subdirectory dispatcher for Flang runtime libraries.

## Important APIs/Data Structures

The relevant CMake controls are `FLANG_RT_ENABLE_STATIC`, `FLANG_RT_ENABLE_SHARED`, `FLANG_RT_INCLUDE_CUF`, and `FLANG_RT_INCLUDE_TESTS`, plus `add_subdirectory()` calls for `quadmath`, `runtime`, `cuda`, and `Testing`.

## Control Flow

When static or shared runtime libraries are enabled, CMake configures quadmath and runtime and optionally CUDA support. If library generation is disabled, it still descends into runtime to generate module files. Tests are added only when requested.

## Dependencies

This file depends on configuration variables established by the outer Flang runtime build and on each subdirectory providing its own CMake target definitions.

## Integration Points

It controls whether `flang_rt.runtime`, `flang_rt.quadmath`, `flang_rt.cuda`, and non-GTest testing helpers participate in the build.

## Risks

Incorrect option combinations can omit libraries or CUDA support unexpectedly. The module-only path still needs runtime CMake to be safe without full library targets.

## Test/Build Signals

Build signals are CMake configuration reaching the expected subdirectories for selected options and generated targets appearing or being omitted according to the flags.
