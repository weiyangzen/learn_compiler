# Research: sources/llvm-project/libc/src/__support/FPUtil/FMA.h

## Purpose
Public FMA facade that chooses hardware builtins when available and otherwise delegates to the generic implementation.

## Important APIs/Data Structures
`fputil::fma<OutType, InType>(x, y, z)` calls `generic::fma`; float and double specializations use `__builtin_elementwise_fma`, `__builtin_fmaf`, or `__builtin_fma` under CPU feature macros.

## Control Flow
Template call defaults to generic exact/rounded logic; preprocessor-enabled specializations replace it with native instructions for supported scalar types.

## Dependencies
Depends on FPUtil peers, local CPP/type-trait support, integer helpers, fenv/math macro proxy headers, and architecture/property macros as declared in the FPUtil CMake graph. Direct include/build references observed here: #include "src/__support/CPP/type_traits.h", #include "src/__support/FPUtil/generic/FMA.h", #include "src/__support/macros/config.h", #include "src/__support/macros/properties/architectures.h", #include "src/__support/macros/properties/cpu_features.h" // LIBC_TARGET_CPU_HAS_FMA

## Integration Points
Integrated by LLVM libc math implementations and FPUtil facades; many targets are also named in FPUtil `CMakeLists.txt` for header-library dependency tracking.

## Risks
Risks concentrate around IEEE-754 edge cases: signaling NaNs, signed zeros, subnormals, overflow/underflow, exception flags, current rounding mode, target-specific feature macros, and constexpr-vs-runtime behavior.

## Test/Build Signals
Build/test signals come from LLVM libc math unit tests, exhaustive/special-case FP tests, fenv exception tests, and architecture build bots that exercise feature macro branches. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
