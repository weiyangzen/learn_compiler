# Research: sources/llvm-project/libc/src/__support/FPUtil/DivisionAndRemainderOperations.h

## Purpose
Implements floating-point remainder-with-quotient support for `remquo`.

## Important APIs/Data Structures
Exports `QUOTIENT_LSB_BITS` and template `remquo(T x, T y, int &q)`. It uses `FPBits`, `NormalFloat`, and `copysign` from manipulation helpers.

## Control Flow
Classifies NaN/inf/zero first, normalizes absolute operands, performs a bit-by-bit integer quotient/remainder loop, then rounds the remainder according to nearest-even quotient rules and reapplies signs.

## Dependencies
Depends on FPUtil peers, local CPP/type-trait support, integer helpers, fenv/math macro proxy headers, and architecture/property macros as declared in the FPUtil CMake graph. Direct include/build references observed here: #include "FPBits.h", #include "ManipulationFunctions.h", #include "NormalFloat.h", #include "src/__support/CPP/type_traits.h", #include "src/__support/common.h", #include "src/__support/macros/config.h"

## Integration Points
Integrated by LLVM libc math implementations and FPUtil facades; many targets are also named in FPUtil `CMakeLists.txt` for header-library dependency tracking.

## Risks
Risks concentrate around IEEE-754 edge cases: signaling NaNs, signed zeros, subnormals, overflow/underflow, exception flags, current rounding mode, target-specific feature macros, and constexpr-vs-runtime behavior.

## Test/Build Signals
Build/test signals come from LLVM libc math unit tests, exhaustive/special-case FP tests, fenv exception tests, and architecture build bots that exercise feature macro branches. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
