# Research: sources/llvm-project/libc/src/__support/FPUtil/Hypot.h

## Purpose
Implements correctly rounded `hypot` for floating-point types under round-to-nearest ties-to-even assumptions.

## Important APIs/Data Structures
Defines `DoubleLength` storage widening and `hypot<T>(x, y)`, using `FPBits`, `cast`, fenv helpers, and integer square-root style mantissa processing.

## Control Flow
Takes absolute values, orders operands, handles NaN/inf/large-gap/zero cases, forms widened `a^2+b^2`, runs digit-by-digit sqrt over mantissas, then rounds and raises overflow/underflow/inexact as needed.

## Dependencies
Depends on FPUtil peers, local CPP/type-trait support, integer helpers, fenv/math macro proxy headers, and architecture/property macros as declared in the FPUtil CMake graph. Direct include/build references observed here: #include "BasicOperations.h", #include "FEnvImpl.h", #include "FPBits.h", #include "cast.h", #include "rounding_mode.h", #include "src/__support/CPP/bit.h", #include "src/__support/CPP/type_traits.h", #include "src/__support/common.h", plus 2 more.

## Integration Points
Integrated by LLVM libc math implementations and FPUtil facades; many targets are also named in FPUtil `CMakeLists.txt` for header-library dependency tracking.

## Risks
Risks concentrate around IEEE-754 edge cases: signaling NaNs, signed zeros, subnormals, overflow/underflow, exception flags, current rounding mode, target-specific feature macros, and constexpr-vs-runtime behavior.

## Test/Build Signals
Build/test signals come from LLVM libc math unit tests, exhaustive/special-case FP tests, fenv exception tests, and architecture build bots that exercise feature macro branches. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
