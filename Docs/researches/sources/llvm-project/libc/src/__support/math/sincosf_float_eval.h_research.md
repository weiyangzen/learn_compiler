# Research: sources/llvm-project/libc/src/__support/math/sincosf_float_eval.h

## Purpose
`sincosf_float_eval.h` implements a float-intermediate evaluation path for single-precision sine and cosine when the build opts into skipping the accurate pass and has float FMA support.

## Important APIs/Data Structures
Important APIs are `sincosf_range_reduction_small`, `sincosf_range_reduction_large`, and the template `sincosf_eval<IS_SIN>(float x)`. It uses `DoubleDouble` for selected constants but aims to keep core computation in float-friendly operations.

## Control Flow
The template classifies the input, handles small values and special values, performs range reduction for small or large magnitudes, evaluates sine/cosine polynomials, and returns either sine or cosine based on the template parameter. The range reducers return quotient multiples and residuals tailored to `pi/32` tables.

## Dependencies
Dependencies include fenv support, `FPBits`, `double_double`, `multiply_add`, `nearest_integer`, and config macros.

## Integration Points
`sinf.h` routes directly to `sincosf_float_eval::sincosf_eval<true>` under the precise macro combination `LIBC_MATH_HAS_SKIP_ACCURATE_PASS`, `LIBC_MATH_HAS_INTERMEDIATE_COMP_IN_FLOAT`, and `LIBC_TARGET_CPU_HAS_FMA_FLOAT`.

## Risks
This path is easy to miss in default testing because it requires a specific macro set. Float-intermediate evaluation has less margin than double-intermediate paths, so exceptional inputs and rounding-sensitive cases must be validated separately.

## Test/Build Signals
Build signals are primarily compile-time: the header must remain inline, namespace-correct, and compatible with the macro gates visible in the file. Runtime confidence should come from libc math conformance tests for normal values, signed zeros, infinities, NaNs, exception flags, errno behavior, and all active rounding modes. A dedicated float-intermediate FMA build is required. Tests should compare sine and cosine template instantiations against the default double-intermediate path over dense float samples.
