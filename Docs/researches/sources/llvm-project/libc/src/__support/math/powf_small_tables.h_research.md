# Research: sources/llvm-project/libc/src/__support/math/powf_small_tables.h

## Purpose
`powf_small_tables.h` supplies the compact-table fast implementation used by `powf.h` when both `LIBC_MATH_HAS_SKIP_ACCURATE_PASS` and `LIBC_MATH_HAS_SMALL_TABLES` are enabled. It trades some large lookup-table footprint for a smaller inline reconstruction path.

## Important APIs/Data Structures
The key API is `LIBC_INLINE LIBC_CONSTEXPR float powf_small_tables(float x, int ex, double lo6, double y6)`. It works with bit-level float assembly through `FPBits`, polynomial evaluation through `PolyEval`, and multiply-add operations for the exponential approximation.

## Control Flow
The helper receives pre-reduced/log-scaled pieces from `powf.h`, computes the exponential approximation using compact constants and a polynomial, adjusts exponent bits, and returns the final float. It is not a standalone public API; it assumes the caller has already handled `powf` classification and range-reduction setup.

## Dependencies
Dependencies are limited to bit utilities, `FPBits`, `PolyEval`, `multiply_add`, `nearest_integer`, common support, optimization macros, and config macros. The file is included conditionally by `powf.h` rather than by public callers.

## Integration Points
Its only listed integration point is the small-table `powf` path. Because it is selected by compile-time macros, it must remain ABI-neutral and inline-compatible with the main `powf` implementation.

## Risks
The helper depends on preconditions established by `powf.h`, so using it independently would be unsafe. Approximation constants are tightly coupled to the surrounding algorithm; changing precision or table layout can break correct rounding in small-table builds.

## Test/Build Signals
Build signals are primarily compile-time: the header must remain inline, namespace-correct, and compatible with the macro gates visible in the file. Runtime confidence should come from libc math conformance tests for normal values, signed zeros, infinities, NaNs, exception flags, errno behavior, and all active rounding modes. Validation should explicitly build the small-table and skip-accurate-pass configuration, then run dense `powf` accuracy and special-case tests because the default larger-table path will not exercise this file.
