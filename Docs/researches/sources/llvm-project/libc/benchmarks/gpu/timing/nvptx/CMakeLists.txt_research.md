# Research: sources/llvm-project/libc/benchmarks/gpu/timing/nvptx/CMakeLists.txt

## Purpose
This CMake file declares the NVPTX timing header library used by GPU benchmarks.

## Important APIs/Data Structures
It calls `add_header_library(nvptx_timing HDRS timing.h DEPENDS ...)`.

## Control Flow
CMake registers the NVPTX timing header and attaches dependencies on stdint, macro support, libc C++ algorithm/array/atomic/type traits, and GPU utilities.

## Dependencies
It depends on libc header-library infrastructure and the listed libc support targets.

## Integration Points
The aggregate timing target depends on this header library, and the selector includes it when `LIBC_TARGET_ARCH_IS_NVPTX` is defined.

## Risks
The header contains NVPTX-specific inline assembly, so it must be compiled with compatible Clang/NVPTX support.

## Test/Build Signals
Successful NVPTX benchmark compilation validates this CMake wiring.
