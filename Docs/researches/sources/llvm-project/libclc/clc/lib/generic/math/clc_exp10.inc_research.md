# Research: sources/llvm-project/libclc/clc/lib/generic/math/clc_exp10.inc

## Purpose
Implements base-10 exponential with range reduction by powers of two and polynomial evaluation tuned to decimal exponent scaling.

## Important APIs/Data Structures
Important entry points/data structures are functions `ln`, `__clc_exp10`. `__CLC_FPSIZE` branches specialize half, float, and double behavior. The implementation relies on `__clc_mad`/`__clc_fma` polynomial evaluation for accuracy and contraction control. Special values are handled explicitly through NaN, infinity, signbit, or unordered predicates.

## Control Flow
Control flow separates exceptional inputs from the normal path, performs exponent or mantissa range reduction, evaluates a polynomial with libclc arithmetic helpers, then reconstructs and fixes overflow, underflow, sign, and NaN cases.

## Dependencies
It depends on libclc helpers `__clc_isnan`, `__clc_mad`, `__clc_fma`, `__clc_ldexp`; libclc type, overload, and gentype macros.

## Integration Points
It is included by generic libclc `.cl` builtin files and instantiated through libclc gentype macros for scalar/vector and half/float/double variants.

## Risks
Primary risks are half, float, and double branches can diverge in edge-case behavior; polynomial constants and range-reduction thresholds are accuracy-sensitive; NaN propagation and signed-zero handling are easy to regress.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths; coverage for half, float, and double instantiations; numerical conformance checks around zeros, infinities, NaNs, subnormals, and threshold values.
