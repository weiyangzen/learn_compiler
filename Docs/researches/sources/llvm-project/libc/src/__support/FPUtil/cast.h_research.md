# Research: sources/llvm-project/libc/src/__support/FPUtil/cast.h

## Purpose
Implements floating-point-to-floating-point conversion with special handling for bfloat16 and float16 paths.

## Important APIs/Data Structures
Template `cast<OutType>(InType x)` is enabled for floating-point inputs/outputs. It uses `FPBits`, `DyadicFloat`, and fenv macros for exceptional conversion behavior.

## Control Flow
Same-type casts return directly. Special bfloat16/float16 paths manually propagate NaNs, signal invalid for signaling NaNs, preserve infinity signs, and round via `DyadicFloat::as`; other conversions use `static_cast`.

## Dependencies
Depends on FPUtil peers, local CPP/type-trait support, integer helpers, fenv/math macro proxy headers, and architecture/property macros as declared in the FPUtil CMake graph. Direct include/build references observed here: #include "FPBits.h", #include "dyadic_float.h", #include "hdr/fenv_macros.h", #include "src/__support/CPP/algorithm.h", #include "src/__support/CPP/type_traits.h", #include "src/__support/macros/properties/types.h"

## Integration Points
Integrated by LLVM libc math implementations and FPUtil facades; many targets are also named in FPUtil `CMakeLists.txt` for header-library dependency tracking.

## Risks
Risks concentrate around IEEE-754 edge cases: signaling NaNs, signed zeros, subnormals, overflow/underflow, exception flags, current rounding mode, target-specific feature macros, and constexpr-vs-runtime behavior.

## Test/Build Signals
Build/test signals come from LLVM libc math unit tests, exhaustive/special-case FP tests, fenv exception tests, and architecture build bots that exercise feature macro branches. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
