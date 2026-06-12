# Research: sources/llvm-project/libc/src/__support/FPUtil/aarch64/nearest_integer.h

## Purpose
Provides AArch64 optimized nearest-integer primitive.

## Important APIs/Data Structures
Exports overloaded `nearest_integer(float)` and `nearest_integer(double)`.

## Control Flow
Uses AArch64 instructions or builtins selected by architecture macros to round to the nearest integral floating value, leaving higher-level rounding APIs to call this target hook.

## Dependencies
Depends on FPUtil peers, local CPP/type-trait support, integer helpers, fenv/math macro proxy headers, and architecture/property macros as declared in the FPUtil CMake graph. Direct include/build references observed here: #include "src/__support/common.h", #include "src/__support/macros/config.h", #include "src/__support/macros/properties/architectures.h"

## Integration Points
Integrated by LLVM libc math implementations and FPUtil facades; many targets are also named in FPUtil `CMakeLists.txt` for header-library dependency tracking.

## Risks
Risks concentrate around IEEE-754 edge cases: signaling NaNs, signed zeros, subnormals, overflow/underflow, exception flags, current rounding mode, target-specific feature macros, and constexpr-vs-runtime behavior.

## Test/Build Signals
Build/test signals come from LLVM libc math unit tests, exhaustive/special-case FP tests, fenv exception tests, and architecture build bots that exercise feature macro branches. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
