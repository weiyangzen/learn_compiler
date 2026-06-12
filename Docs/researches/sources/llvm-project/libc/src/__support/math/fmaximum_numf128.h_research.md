# Research: sources/llvm-project/libc/src/__support/math/fmaximum_numf128.h

## Purpose
This header implements `fmaximum_numf128` as a compact inline libc math support wrapper. The function returns the numeric maximum variant that prefers numeric operands over NaNs; it keeps the exported math spelling separate from the reusable FPUtil implementation.

## Important APIs/Data Structures
- Exported API: `LIBC_INLINE constexpr float128 fmaximum_numf128(float128 x, float128 y)` in `LIBC_NAMESPACE_DECL::math`.
- Signature details: parameters are `float128 x, float128 y` and the result type is `float128`.
- Core primitive: `fputil::fmaximum_num`.
- Data structures: no persistent local data structures; behavior is carried by the argument types and FPUtil templates/helpers.

## Control Flow
The wrapper enters the libc namespace, evaluates any compile-time type guards, and dispatches directly to `fputil::fmaximum_num`. There is no local loop, table lookup, or hand-written bit manipulation in this file.

## Dependencies
Includes: "include/llvm-libc-types/float128.h", "src/__support/FPUtil/BasicOperations.h", "src/__support/macros/config.h".
Observed FPUtil calls: `fputil::fmaximum_num`.
Feature notes: compiled only when `float128` support is enabled.

## Integration Points
Public libc math functions can include this header to get the implementation body for a specific overload/suffix. It is intentionally independent from approximation-heavy math files and depends on FPUtil for conformance-sensitive behavior such as NaN ordering, signed zeros, exception flags, and rounding.

## Risks
The main risk is semantic mismatch between the wrapper name and the chosen FPUtil helper, especially for the `fmaximum*` variants where NaN and magnitude rules differ subtly from `fmax`. Type-gated variants can also fail to compile if `float16`, `float128`, or `bfloat16` availability macros drift from the included type headers.

## Test/Build Signals
Useful build signals are header-only compile tests across enabled and disabled feature configurations. Runtime tests should cover ordinary operands, equal operands, signed zeros, infinities, quiet/signaling NaNs where supported, and rounding/exception-sensitive cases delegated to FPUtil.
