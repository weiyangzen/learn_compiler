# Research: sources/llvm-project/libc/src/__support/FPUtil/PolyEval.h

## Purpose
Implements polynomial evaluation helpers using Horner's scheme.

## Important APIs/Data Structures
Exports overloads of `polyeval` and `altpolyeval`, split by whether `T` is larger than a pointer so large values pass by const reference. `polyeval` uses `multiply_add` when available.

## Control Flow
Recursive variadic evaluation reduces to the one-coefficient base case; normal polynomial uses `a0 + x * rest` through multiply-add, alternating polynomial uses direct subtraction.

## Dependencies
Depends on FPUtil peers, local CPP/type-trait support, integer helpers, fenv/math macro proxy headers, and architecture/property macros as declared in the FPUtil CMake graph. Direct include/build references observed here: #include "multiply_add.h", #include "src/__support/CPP/type_traits.h", #include "src/__support/common.h", #include "src/__support/macros/config.h"

## Integration Points
Integrated by LLVM libc math implementations and FPUtil facades; many targets are also named in FPUtil `CMakeLists.txt` for header-library dependency tracking.

## Risks
Risks concentrate around IEEE-754 edge cases: signaling NaNs, signed zeros, subnormals, overflow/underflow, exception flags, current rounding mode, target-specific feature macros, and constexpr-vs-runtime behavior.

## Test/Build Signals
Build/test signals come from LLVM libc math unit tests, exhaustive/special-case FP tests, fenv exception tests, and architecture build bots that exercise feature macro branches. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
