# Research: sources/llvm-project/libc/src/__support/FPUtil/generic/FMA.h

## Purpose
Implements generic fused multiply-add algorithms for floating-point types.

## Important APIs/Data Structures
Exports `generic::fma<OutType, InType>`, a float specialization, helper `is_unsigned_integral_or_big_int_v`, and the main template using `FPBits`, `UInt`, `DyadicFloat`, rounding mode, and fenv macros.

## Control Flow
Handles NaN/inf/zero special cases, computes exact product/sum with widened integer mantissas, normalizes the result, and rounds once into the output type. Float has a double-based correction path for default rounding.

## Dependencies
Depends on FPUtil peers, local CPP/type-trait support, integer helpers, fenv/math macro proxy headers, and architecture/property macros as declared in the FPUtil CMake graph. Direct include/build references observed here: #include "src/__support/CPP/bit.h", #include "src/__support/CPP/limits.h", #include "src/__support/CPP/type_traits.h", #include "src/__support/FPUtil/BasicOperations.h", #include "src/__support/FPUtil/FPBits.h", #include "src/__support/FPUtil/cast.h", #include "src/__support/FPUtil/dyadic_float.h", #include "src/__support/FPUtil/rounding_mode.h", plus 5 more.

## Integration Points
Integrated by LLVM libc math implementations and FPUtil facades; many targets are also named in FPUtil `CMakeLists.txt` for header-library dependency tracking.

## Risks
Risks concentrate around IEEE-754 edge cases: signaling NaNs, signed zeros, subnormals, overflow/underflow, exception flags, current rounding mode, target-specific feature macros, and constexpr-vs-runtime behavior.

## Test/Build Signals
Build/test signals come from LLVM libc math unit tests, exhaustive/special-case FP tests, fenv exception tests, and architecture build bots that exercise feature macro branches. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
