# Research: sources/llvm-project/libc/benchmarks/gpu/src/ctype/CMakeLists.txt

## Purpose
This CMake file defines GPU ctype benchmark targets.

## Important APIs/Data Structures
It creates the `libc-gpu-ctype-benchmarks` custom target and calls `add_benchmark()` for `isalnum_benchmark` and `isalpha_benchmark`.

## Control Flow
Configuration registers each benchmark source with its libc ctype dependency and loader thread arguments where provided.

## Dependencies
It depends on the GPU benchmark framework CMake function, `libc.src.ctype.isalnum`, and `libc.src.ctype.isalpha`.

## Integration Points
The targets compile ctype benchmark source files that statically register benchmark cases with `LibcGpuBenchmark`.

## Risks
`isalpha_benchmark` omits explicit loader thread arguments while `isalnum_benchmark` requests 64 threads, so runtime comparability depends on inherited/default loader behavior.

## Test/Build Signals
Building the ctype benchmark targets and seeing registered rows in GPU benchmark output are the main signals.
