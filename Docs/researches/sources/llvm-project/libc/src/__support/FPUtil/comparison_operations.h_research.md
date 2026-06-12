# Research: sources/llvm-project/libc/src/__support/FPUtil/comparison_operations.h

## Purpose
Implements IEEE 754 comparison predicates for libc floating-point types.

## Important APIs/Data Structures
Exports `equals`, `less_than`, `greater_than`, `less_than_or_equals`, and `greater_than_or_equals`; all are SFINAE-enabled for floating-point types and operate through `FPBits`.

## Control Flow
Comparisons classify NaNs and zeros first, raise FE_INVALID for signaling/ordered comparisons with NaN, normalize signed-zero equality, and otherwise compare raw bit patterns with sign-aware ordering.

## Dependencies
Depends on FPUtil peers, local CPP/type-trait support, integer helpers, fenv/math macro proxy headers, and architecture/property macros as declared in the FPUtil CMake graph. Direct include/build references observed here: #include "FEnvImpl.h", #include "FPBits.h", #include "src/__support/CPP/type_traits.h", #include "src/__support/macros/config.h"

## Integration Points
Integrated by LLVM libc math implementations and FPUtil facades; many targets are also named in FPUtil `CMakeLists.txt` for header-library dependency tracking.

## Risks
Risks concentrate around IEEE-754 edge cases: signaling NaNs, signed zeros, subnormals, overflow/underflow, exception flags, current rounding mode, target-specific feature macros, and constexpr-vs-runtime behavior.

## Test/Build Signals
Build/test signals come from LLVM libc math unit tests, exhaustive/special-case FP tests, fenv exception tests, and architecture build bots that exercise feature macro branches. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
