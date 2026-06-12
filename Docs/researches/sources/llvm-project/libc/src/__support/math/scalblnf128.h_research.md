# Research: sources/llvm-project/libc/src/__support/math/scalblnf128.h

## Purpose
`sources/llvm-project/libc/src/__support/math/scalblnf128.h` implements the inline `scalblnf128(float128 x, long n)` scaling operation. It multiplies `x` by an integral power of two by forwarding to the shared `ldexp` implementation.

## Important APIs/Data Structures
The public API is `LIBC_INLINE constexpr float128 scalblnf128(float128 x, long n)`. The only meaningful operation is `fputil::ldexp(x, n)`. The file has no local tables or helper classes. It is compiled only when `LIBC_TYPES_HAS_FLOAT128` is available via the float128 type header.

## Control Flow
At compile time the header rejects non-binary floating-point radix with `#if FLT_RADIX != 2`. At runtime the function simply returns `fputil::ldexp(x, n)`, leaving overflow, underflow, subnormal, NaN, infinity, and signed-zero handling to FPUtil.

## Dependencies
Dependencies are `hdr/float_macros.h`, `src/__support/FPUtil/ManipulationFunctions.h`, and `src/__support/macros/config.h`, with optional type headers for bfloat16, float16, or float128 variants.

## Integration Points
This file is the type-specific implementation header for the exported `scalblnf128` symbol. It shares the same backend as `ldexp`, so scaling behavior is integrated with the rest of libc's exponent-manipulation utilities.

## Risks
The visible risk is the binary-radix assumption; unsupported radix configurations intentionally fail to build. Boundary behavior depends entirely on `fputil::ldexp`, so changes there affect all `scalbn` and `scalbln` variants. The `long` exponent type must match the C API for this variant.

## Test/Build Signals
Build signals are primarily compile-time: the header must remain inline, namespace-correct, and compatible with the macro gates visible in the file. Runtime confidence should come from libc math conformance tests for normal values, signed zeros, infinities, NaNs, exception flags, errno behavior, and all active rounding modes. Tests should focus on exponent limits, overflow, underflow, subnormal transitions, exact powers of two, signed zeros, infinities, NaNs, and the `int` versus `long` exponent signatures.
