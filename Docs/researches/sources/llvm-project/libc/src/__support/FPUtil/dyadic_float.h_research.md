# Research: sources/llvm-project/libc/src/__support/FPUtil/dyadic_float.h

## Purpose
Implements a high-precision dyadic floating-point representation for internal math algorithms.

## Important APIs/Data Structures
Defines `rounding_direction<Bits>`, `DyadicFloat<Bits>` with sign, exponent, and `UInt<Bits>` mantissa, conversions from/to native FP, normalization/shift helpers, and arithmetic helpers like `quick_add`, `quick_sub`, `quick_mul`, `quick_div`, `pow_n`, and `mul_pow_2`.

## Control Flow
Values are normalized into integer mantissa plus exponent, arithmetic aligns or widens mantissas, and conversion back consults current rounding mode and raises errno/fenv effects when requested.

## Dependencies
Depends on FPUtil peers, local CPP/type-trait support, integer helpers, fenv/math macro proxy headers, and architecture/property macros as declared in the FPUtil CMake graph. Direct include/build references observed here: #include "FEnvImpl.h", #include "FPBits.h", #include "hdr/errno_macros.h", #include "hdr/fenv_macros.h", #include "multiply_add.h", #include "rounding_mode.h", #include "src/__support/CPP/type_traits.h", #include "src/__support/big_int.h", plus 4 more.

## Integration Points
Integrated by LLVM libc math implementations and FPUtil facades; many targets are also named in FPUtil `CMakeLists.txt` for header-library dependency tracking.

## Risks
Risks concentrate around IEEE-754 edge cases: signaling NaNs, signed zeros, subnormals, overflow/underflow, exception flags, current rounding mode, target-specific feature macros, and constexpr-vs-runtime behavior.

## Test/Build Signals
Build/test signals come from LLVM libc math unit tests, exhaustive/special-case FP tests, fenv exception tests, and architecture build bots that exercise feature macro branches. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
