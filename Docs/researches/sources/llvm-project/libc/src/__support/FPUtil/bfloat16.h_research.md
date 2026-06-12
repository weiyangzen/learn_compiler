# Research: sources/llvm-project/libc/src/__support/FPUtil/bfloat16.h

## Purpose
Defines libc's `BFloat16` type and arithmetic/comparison support.

## Important APIs/Data Structures
`BFloat16` stores `uint16_t bits`, has constructors from floating types, conversion to float and integrals, comparisons, unary minus, arithmetic operators, and compound assignment. It integrates with `FPBits`, `cast`, generic add/sub/div/mul, and comparison operations.

## Control Flow
Construction converts through FP utilities, comparisons delegate to fputil predicates, arithmetic calls generic FP algorithms or casts through wider types, and bit-level operations preserve bfloat16 encoding.

## Dependencies
Depends on FPUtil peers, local CPP/type-trait support, integer helpers, fenv/math macro proxy headers, and architecture/property macros as declared in the FPUtil CMake graph. Direct include/build references observed here: #include "hdr/stdint_proxy.h", #include "src/__support/CPP/bit.h", #include "src/__support/CPP/type_traits.h", #include "src/__support/FPUtil/cast.h", #include "src/__support/FPUtil/comparison_operations.h", #include "src/__support/FPUtil/dyadic_float.h", #include "src/__support/FPUtil/generic/add_sub.h", #include "src/__support/FPUtil/generic/div.h", plus 3 more.

## Integration Points
Integrated by LLVM libc math implementations and FPUtil facades; many targets are also named in FPUtil `CMakeLists.txt` for header-library dependency tracking.

## Risks
Risks concentrate around IEEE-754 edge cases: signaling NaNs, signed zeros, subnormals, overflow/underflow, exception flags, current rounding mode, target-specific feature macros, and constexpr-vs-runtime behavior.

## Test/Build Signals
Build/test signals come from LLVM libc math unit tests, exhaustive/special-case FP tests, fenv exception tests, and architecture build bots that exercise feature macro branches. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
