# Research: sources/llvm-project/libc/src/__support/math/range_reduction_double_nofma.h

## Purpose
`range_reduction_double_nofma.h` supplies the non-FMA implementation of `LargeRangeReduction::fast` for double-precision trigonometric functions. It turns a large finite double into a quotient `k` and a double-double residual modulo `pi/128`.

## Important APIs/Data Structures
The central API is `LIBC_INLINE unsigned LargeRangeReduction::fast(double x, DoubleDouble &u)`. It uses the common `ONE_TWENTY_EIGHT_OVER_PI` table and defines a `SIN_K_PI_OVER_128` lookup table for sine values at multiples of `pi/128`. The table is 65 entries in small-table builds or expands toward direct lookup otherwise.

## Control Flow
The function scales the input into a normalized high-exponent window, selects table digits based on exponent chunks, forms exact or compensated products, extracts the nearest integer quotient contribution, and multiplies the fractional remainder by `pi/128` to produce `u`. The non-FMA path chooses arithmetic sequences appropriate for the available hardware precision model.

## Dependencies
It depends on `FPBits`, `DoubleDouble`, `multiply_add`, `nearest_integer`, config macros, and `range_reduction_double_common.h`.

## Integration Points
`sin.h` and `sincos.h` select this header with `LIBC_TARGET_CPU_HAS_FMA_DOUBLE`. The quotient drives sine/cosine table lookup, and the residual feeds `sincos_eval.h` for polynomial evaluation.

## Risks
The fast path's error bounds depend on exact product splitting and on using the table digits with the intended arithmetic model. A mismatch between selected header and target FMA capability can change rounding behavior. The sine table must remain aligned with the quotient modulo 256.

## Test/Build Signals
Build signals are primarily compile-time: the header must remain inline, namespace-correct, and compatible with the macro gates visible in the file. Runtime confidence should come from libc math conformance tests for normal values, signed zeros, infinities, NaNs, exception flags, errno behavior, and all active rounding modes. The non-FMA build should be tested independently, especially for large finite doubles, table boundary indices, small-table macro combinations, and cases that trigger the accurate Float128 fallback in callers.
