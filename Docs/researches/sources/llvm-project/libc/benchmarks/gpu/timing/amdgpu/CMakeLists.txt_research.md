# Research: sources/llvm-project/libc/benchmarks/gpu/timing/amdgpu/CMakeLists.txt

## Purpose
This CMake file declares the AMDGPU timing header library used by GPU benchmarks.

## Important APIs/Data Structures
It calls `add_header_library(amdgpu_timing HDRS timing.h DEPENDS ...)`.

## Control Flow
CMake registers the AMDGPU timing header and attaches dependencies on stdint, macro support, libc C++ algorithm/array/atomic/type traits, and GPU utilities.

## Dependencies
It depends on libc header-library infrastructure and the listed libc support targets.

## Integration Points
The aggregate timing target depends on this header library, and `timing.h` selects it when `LIBC_TARGET_ARCH_IS_AMDGPU` is defined.

## Risks
Missing support dependencies would break GPU benchmark framework builds. The header contains inline assembly, so compile validation happens only for AMDGPU-targeted builds.

## Test/Build Signals
Successful CMake target creation and AMDGPU benchmark compilation validate this file.
