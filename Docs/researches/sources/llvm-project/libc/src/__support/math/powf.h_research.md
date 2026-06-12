# Research: sources/llvm-project/libc/src/__support/math/powf.h

## Purpose
`powf.h` implements the single-precision `math::powf(float x, float y)` algorithm used by LLVM libc. It handles the full C math surface for `powf`, including fast paths for common bases/exponents, exceptional values, rounding-sensitive hard cases, and an accurate fallback when the build has not opted into skipping the accurate pass.

## Important APIs/Data Structures
The public API is `LIBC_INLINE float powf(float x, float y)`. Internally it defines helpers such as `is_odd_integer`, `is_integer`, `larger_exponent`, and `powf_double_double`, plus precision tables `LOG2_R_DD`, `LOG2_R_TD`, and `LOG2_R2_DD`. The implementation uses `DoubleDouble` and `TripleDouble` accumulators to approximate `y * log2(x)` and then reconstruct `2^z`.

## Control Flow
The function first classifies `x` and `y` with `FPBits`, taking early exits for zero, one, infinities, NaNs, negative bases, integer exponents, and shortcuts such as powers of two, powers of ten, and square root when the arguments match. For the general case it range-reduces `x`, evaluates log2-related terms with table lookups and polynomials, multiplies by `y`, then evaluates an exponential reconstruction. Builds without `LIBC_MATH_HAS_SKIP_ACCURATE_PASS` use an initial double-double result plus Ziv-style accuracy checks and a more precise pass for unresolved cases.

## Dependencies
The header includes common exponential constants and, depending on `LIBC_MATH_HAS_SKIP_ACCURATE_PASS` and `LIBC_MATH_HAS_SMALL_TABLES`, either `powf_small_tables.h` or larger exp/log tables and `exp2f.h`/`exp10f.h`. It also depends on `FPBits`, `PolyEval`, `double_double`, `triple_double`, `multiply_add`, `nearest_integer`, `sqrt`, `CPP::bit`, and libc configuration macros.

## Integration Points
This file is the implementation endpoint for the public `powf` symbol. It integrates with exp2/exp10/sqrt helpers for important special cases, with table-selection macros for size-versus-accuracy builds, and with FPUtil exception/bit utilities for IEEE behavior.

## Risks
The risks are high because `powf` combines classification, integer-exponent sign rules, table-driven range reduction, polynomial approximation, and active rounding behavior. Table constants must stay synchronized with the algorithms and their documented Sollya generation constraints. Macro combinations can materially change precision and table usage, so size-optimized builds need separate validation.

## Test/Build Signals
Build signals are primarily compile-time: the header must remain inline, namespace-correct, and compatible with the macro gates visible in the file. Runtime confidence should come from libc math conformance tests for normal values, signed zeros, infinities, NaNs, exception flags, errno behavior, and all active rounding modes. The strongest signals are exhaustive or high-density `powf` accuracy tests, special-case conformance tests for negative bases and integral `y`, all rounding modes, and build coverage with and without small tables, FMA, and accurate-pass macros.
