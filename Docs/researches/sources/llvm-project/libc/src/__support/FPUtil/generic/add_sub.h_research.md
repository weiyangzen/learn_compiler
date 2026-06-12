# Research: sources/llvm-project/libc/src/__support/FPUtil/generic/add_sub.h

## Purpose
Implements generic correctly rounded floating-point addition and subtraction for output precision no wider than input precision.

## Important APIs/Data Structures
Exports `add_or_sub<IsSub, OutType, InType>`, `add`, and `sub`. Uses `FPBits`, `DyadicFloat`, `cast`, rounding mode, fenv, and `BasicOperations`.

## Control Flow
Classifies NaN/inf/zero cases first, determines effective add/subtract from signs, aligns mantissas with guard bits, performs dyadic arithmetic, rounds into the output type, and raises invalid/overflow/underflow/inexact as required.

## Dependencies
Depends on FPUtil peers, local CPP/type-trait support, integer helpers, fenv/math macro proxy headers, and architecture/property macros as declared in the FPUtil CMake graph. Direct include/build references observed here: #include "hdr/fenv_macros.h", #include "src/__support/CPP/algorithm.h", #include "src/__support/CPP/bit.h", #include "src/__support/CPP/type_traits.h", #include "src/__support/FPUtil/BasicOperations.h", #include "src/__support/FPUtil/FEnvImpl.h", #include "src/__support/FPUtil/FPBits.h", #include "src/__support/FPUtil/cast.h", plus 5 more.

## Integration Points
Integrated by LLVM libc math implementations and FPUtil facades; many targets are also named in FPUtil `CMakeLists.txt` for header-library dependency tracking.

## Risks
Risks concentrate around IEEE-754 edge cases: signaling NaNs, signed zeros, subnormals, overflow/underflow, exception flags, current rounding mode, target-specific feature macros, and constexpr-vs-runtime behavior.

## Test/Build Signals
Build/test signals come from LLVM libc math unit tests, exhaustive/special-case FP tests, fenv exception tests, and architecture build bots that exercise feature macro branches. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
