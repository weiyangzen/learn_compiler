# Research: sources/llvm-project/libc/src/__support/FPUtil/BasicOperations.h

## Purpose
Collects basic floating-point helper operations used by math functions, including abs, min/max variants, magnitude variants, fdim, canonicalization, NaN signaling tests, and total ordering helpers.

## Important APIs/Data Structures
Important APIs include `abs`, `fmin`, `fmax`, `fmaximum`, `fminimum`, `_num` and `_mag` variants, `fdim`, `issignaling_impl`, `canonicalize`, and comparison/order helpers. They operate primarily through `FPBits<T>` and `DyadicFloat` with type-trait SFINAE.

## Control Flow
Most functions first classify operands with `FPBits`, handle NaNs/signed zero/inf special cases, optionally raise FE_INVALID, and then choose bit-level or builtin min/max paths. `fdim` computes positive difference with overflow-aware dyadic arithmetic.

## Dependencies
Depends on FPUtil peers, local CPP/type-trait support, integer helpers, fenv/math macro proxy headers, and architecture/property macros as declared in the FPUtil CMake graph. Direct include/build references observed here: #include "FEnvImpl.h", #include "FPBits.h", #include "dyadic_float.h", #include "src/__support/CPP/type_traits.h", #include "src/__support/big_int.h", #include "src/__support/common.h", #include "src/__support/macros/config.h", #include "src/__support/macros/optimization.h" // LIBC_UNLIKELY, plus 3 more.

## Integration Points
Integrated by LLVM libc math implementations and FPUtil facades; many targets are also named in FPUtil `CMakeLists.txt` for header-library dependency tracking.

## Risks
Risks concentrate around IEEE-754 edge cases: signaling NaNs, signed zeros, subnormals, overflow/underflow, exception flags, current rounding mode, target-specific feature macros, and constexpr-vs-runtime behavior.

## Test/Build Signals
Build/test signals come from LLVM libc math unit tests, exhaustive/special-case FP tests, fenv exception tests, and architecture build bots that exercise feature macro branches. The corresponding header-library dependency should stay aligned with the includes and any macro-gated target path.
