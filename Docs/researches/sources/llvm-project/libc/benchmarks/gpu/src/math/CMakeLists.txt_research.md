# Research: sources/llvm-project/libc/benchmarks/gpu/src/math/CMakeLists.txt

## Purpose
This CMake file defines GPU math benchmark targets and optional vendor math-library comparison flags.

## Important APIs/Data Structures
It creates `libc-gpu-math-benchmarks`, computes `math_benchmark_flags`, and calls `add_benchmark()` for `atan2`, `exp`, `expf`, `expf16`, `log`, `logf`, `logf16`, and `sin` benchmarks.

## Control Flow
For NVPTX it looks for CUDA libdevice and adds Clang bitcode-link flags plus `NVPTX_MATH_FOUND`. For AMDGPU it looks for AMDDeviceLibs/OCML and adds bitcode-link flags plus `AMDGPU_MATH_FOUND`. Each benchmark target links the needed libc math entrypoint and requests 64 loader threads.

## Dependencies
It depends on the GPU benchmark CMake helpers, CUDA toolkit or AMDDeviceLibs when available, libc math targets, stdint proxy, macro/property headers, and optional sign support.

## Integration Points
The file connects concrete GPU math benchmark sources to libc math implementations and optionally to vendor reference functions declared in `platform.h`.

## Risks
Vendor comparison benchmarks only compile when external bitcode libraries are found. Incorrect libdevice/OCML paths or missing target dependencies can silently omit comparison macros or fail compilation.

## Test/Build Signals
CMake messages/compile definitions indicate vendor math availability; successful build creates math benchmark executables under the GPU benchmark suite.
