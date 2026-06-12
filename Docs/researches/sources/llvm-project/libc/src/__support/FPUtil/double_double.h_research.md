# Research: sources/llvm-project/libc/src/__support/FPUtil/double_double.h

## Purpose
Provides double-double and float-float arithmetic helpers based on `NumberPair`.

## Important APIs/Data Structures
Defines `DefaultSplit`, aliases `DoubleDouble` and `FloatFloat`, exact/quick add and multiplication routines, `split`, `TargetHasFmaInstruction`, a `multiply_add<DoubleDouble>` specialization, and division for number pairs.

## Control Flow
Uses error-free transforms such as Fast2Sum, Dekker splitting, and FMA-assisted products when available. Pair operations preserve high/low components to extend precision.

## Dependencies
Depends on FPUtil peers, local CPP/type-trait support, integer helpers, fenv/math macro proxy headers, and architecture/property macros as declared in the FPUtil CMake graph. Direct include/build references observed here: #include "multiply_add.h", #include "src/__support/common.h", #include "src/__support/macros/config.h", #include "src/__support/macros/properties/cpu_features.h" // LIBC_TARGET_CPU_HAS_FMA, #include "src/__support/number_pair.h"

## Integration Points
Integrated by LLVM libc math implementations and FPUtil facades; many targets are also named in FPUtil `CMakeLists.txt` for header-library dependency tracking.

## Risks
Risks concentrate around IEEE-754 edge cases: signaling NaNs, signed zeros, subnormals, overflow/underflow, exception flags, current rounding mode, target-specific feature macros, and constexpr-vs-runtime behavior.

## Test/Build Signals
Build/test signals come from LLVM libc math unit tests, exhaustive/special-case FP tests, fenv exception tests, and architecture build bots that exercise feature macro branches. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
