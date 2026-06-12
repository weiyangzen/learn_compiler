# Research: sources/llvm-project/libc/src/__support/FPUtil/ManipulationFunctions.h

## Purpose
Implements common floating-point manipulation APIs used by math entry points.

## Important APIs/Data Structures
Exports `frexp`, `modf`, `copysign`, `intlogb`, `logb`, `ldexp`, `nextafter`, and `nextupdown` templates plus `IntLogbConstants` specializations.

## Control Flow
Each function classifies with `FPBits`, handles exceptional zero/inf/NaN cases, uses `NormalFloat` or `DyadicFloat` for normalized exponent manipulation, and raises errno/fenv effects through `FEnvImpl` wrappers.

## Dependencies
Depends on FPUtil peers, local CPP/type-trait support, integer helpers, fenv/math macro proxy headers, and architecture/property macros as declared in the FPUtil CMake graph. Direct include/build references observed here: #include "FPBits.h", #include "NearestIntegerOperations.h", #include "NormalFloat.h", #include "cast.h", #include "dyadic_float.h", #include "rounding_mode.h", #include "hdr/math_macros.h", #include "src/__support/CPP/bit.h", plus 8 more.

## Integration Points
Integrated by LLVM libc math implementations and FPUtil facades; many targets are also named in FPUtil `CMakeLists.txt` for header-library dependency tracking.

## Risks
Risks concentrate around IEEE-754 edge cases: signaling NaNs, signed zeros, subnormals, overflow/underflow, exception flags, current rounding mode, target-specific feature macros, and constexpr-vs-runtime behavior.

## Test/Build Signals
Build/test signals come from LLVM libc math unit tests, exhaustive/special-case FP tests, fenv exception tests, and architecture build bots that exercise feature macro branches. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
