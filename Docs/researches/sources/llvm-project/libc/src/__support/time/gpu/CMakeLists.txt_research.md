# Research: sources/llvm-project/libc/src/__support/time/gpu/CMakeLists.txt

## Purpose
Defines GPU time utility and `clock_gettime` object targets.

## Important APIs/Data Structures
Targets are `time_utils` and `clock_gettime`.

## Control Flow
The file builds `time_utils.cpp` with `time_utils.h`, then builds `clock_gettime.cpp` depending on the utility target and clock/timespec headers.

## Dependencies
Depends on GPU time macros, `clock_t`, clock IDs, `timespec`, and the GPU utility support layer.

## Integration Points
Used by parent time CMake on GPU targets to provide monotonic device timing.

## Risks
The implementation supports only target architectures handled in `time_utils.h`. Unsupported GPU architectures hard-error.

## Test/Build Signals
AMDGPU/SPIR-V and NVPTX builds should verify macro selection, symbol emission for AMD-style clock frequency, and monotonic clock behavior.
