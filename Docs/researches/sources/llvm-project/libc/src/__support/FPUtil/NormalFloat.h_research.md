# Research: sources/llvm-project/libc/src/__support/FPUtil/NormalFloat.h

## Purpose
Stores finite nonzero floating-point values in normalized sign/exponent/mantissa form.

## Important APIs/Data Structures
`NormalFloat<T>` holds `exponent`, `mantissa`, `sign`, `ONE`, constructors from sign/exponent/mantissa, native `T`, or `FPBits<T>`, `cmp`, `mul2`, and conversion back to `T`; long double x86-80 has specializations.

## Control Flow
Initialization ignores special encodings, normalizes subnormals by shifting mantissa, and conversion handles overflow to inf, subnormal generation, and round-to-nearest-even mantissa loss.

## Dependencies
Depends on FPUtil peers, local CPP/type-trait support, integer helpers, fenv/math macro proxy headers, and architecture/property macros as declared in the FPUtil CMake graph. Direct include/build references observed here: #include "FPBits.h", #include "hdr/stdint_proxy.h", #include "src/__support/CPP/type_traits.h", #include "src/__support/common.h", #include "src/__support/macros/config.h"

## Integration Points
Integrated by LLVM libc math implementations and FPUtil facades; many targets are also named in FPUtil `CMakeLists.txt` for header-library dependency tracking.

## Risks
Risks concentrate around IEEE-754 edge cases: signaling NaNs, signed zeros, subnormals, overflow/underflow, exception flags, current rounding mode, target-specific feature macros, and constexpr-vs-runtime behavior.

## Test/Build Signals
Build/test signals come from LLVM libc math unit tests, exhaustive/special-case FP tests, fenv exception tests, and architecture build bots that exercise feature macro branches. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
