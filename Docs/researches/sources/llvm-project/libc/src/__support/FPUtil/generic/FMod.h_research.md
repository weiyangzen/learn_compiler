# Research: sources/llvm-project/libc/src/__support/FPUtil/generic/FMod.h

## Purpose
Implements generic `fmod` through integer remainder algorithms.

## Important APIs/Data Structures
Defines division helpers `FModDivisionSimpleHelper`, `FModDivisionInvMultHelper`, and class template `FMod<T>::eval`. It uses `FPBits`, type traits, bit utilities, and fenv helpers.

## Control Flow
`eval` pre-checks NaN/inf/zero/domain cases, normalizes positive mantissas/exponents, reduces the numerator with shifted integer modulo or reciprocal multiplication, then reconstructs a signed floating remainder.

## Dependencies
Depends on FPUtil peers, local CPP/type-trait support, integer helpers, fenv/math macro proxy headers, and architecture/property macros as declared in the FPUtil CMake graph. Direct include/build references observed here: #include "src/__support/CPP/bit.h", #include "src/__support/CPP/limits.h", #include "src/__support/CPP/type_traits.h", #include "src/__support/FPUtil/FEnvImpl.h", #include "src/__support/FPUtil/FPBits.h", #include "src/__support/macros/config.h", #include "src/__support/macros/optimization.h" // LIBC_UNLIKELY

## Integration Points
Integrated by LLVM libc math implementations and FPUtil facades; many targets are also named in FPUtil `CMakeLists.txt` for header-library dependency tracking.

## Risks
Risks concentrate around IEEE-754 edge cases: signaling NaNs, signed zeros, subnormals, overflow/underflow, exception flags, current rounding mode, target-specific feature macros, and constexpr-vs-runtime behavior.

## Test/Build Signals
Build/test signals come from LLVM libc math unit tests, exhaustive/special-case FP tests, fenv exception tests, and architecture build bots that exercise feature macro branches. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
