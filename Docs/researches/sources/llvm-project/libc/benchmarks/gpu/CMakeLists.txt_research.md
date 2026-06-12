# Research: sources/llvm-project/libc/benchmarks/gpu/CMakeLists.txt

## Purpose
This CMake file configures the GPU benchmark framework library and benchmark targets for LLVM libc GPU builds.

## Important APIs/Data Structures
It defines `add_benchmark()` for hermetic GPU benchmark executables and `add_benchmark_framework_library()` for framework libraries, creates the `gpu-benchmark` target, and builds `LibcGpuBenchmark.hermetic`.

## Control Flow
Configuration adds timing support, defines helper functions, requires the target to support `clock`, builds hermetic benchmarks linked with `LibcGpuBenchmark.hermetic`, applies LTO, and then adds the GPU benchmark source subdirectory.

## Dependencies
It depends on libc hermetic test CMake helpers, GPU timing headers, libc support libraries, GPU utilities, time/clock, printf, fixed vector, atomics, FP utilities, and benchmark source files.

## Integration Points
All GPU ctype and math benchmarks link against the framework target defined here and become dependencies of the umbrella `gpu-benchmark` target.

## Risks
The file fatally rejects targets without `clock`. Hermetic compile options include `-nostdinc++` and GPU LTO, so missing libc support dependencies or target-specific toolchain support will fail the build.

## Test/Build Signals
CMake target generation, successful build of `LibcGpuBenchmark.hermetic`, and runnable hermetic GPU benchmark targets are the build signals.
