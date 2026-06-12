# Research: sources/llvm-project/libc/src/__support/math/sinf.h

## Purpose
`sinf.h` implements the single-precision `math::sinf(float x)` function. It chooses between a specialized float-intermediate FMA path and the default double-intermediate range-reduction and polynomial path.

## Important APIs/Data Structures
The public API is `LIBC_INLINE float sinf(float x)`. In the default path it uses `FPBits<float>`, `sincosf_utils_internal`, optional exception constants, and the FMA or non-FMA range-reduction helpers selected through `sincosf_utils.h`.

## Control Flow
The function handles very small values with rounded `sin(x) ~= x`, evaluates a direct degree-9 polynomial for `|x| <= pi/16`, checks a known exceptional input when accurate pass is active, handles NaNs and infinities, then performs shared `sincosf_eval` range reduction and combines the components with the sine addition formula.

## Dependencies
Dependencies include FP basic operations, fenv support, `FPBits`, `PolyEval`, `multiply_add`, rounding-mode helpers, config and optimization macros, CPU feature macros, and either `sincosf_float_eval.h` or `sincosf_utils.h` plus range-reduction headers.

## Integration Points
`sinf` shares tables and polynomial code with `sincosf`. The macro-selected float-intermediate path is a separate integration with `sincosf_float_eval.h` for size or performance-oriented builds.

## Risks
There are multiple algorithm branches with different precision assumptions. The direct small polynomial, exception table, and shared range-reduction path must agree at boundaries. Missing tests for the float-intermediate macro path can hide regressions.

## Test/Build Signals
Build signals are primarily compile-time: the header must remain inline, namespace-correct, and compatible with the macro gates visible in the file. Runtime confidence should come from libc math conformance tests for normal values, signed zeros, infinities, NaNs, exception flags, errno behavior, and all active rounding modes. Dense float sweeps are feasible and should be run for default, FMA, non-FMA, and float-intermediate configurations, with directed rounding and exceptional inputs included.
