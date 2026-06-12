# Research: sources/llvm-project/libclc/clc/lib/generic/math/clc_expm1.inc

## Purpose
Implements `exp(x) - 1` using a cancellation-resistant path for small inputs and normal exponential reconstruction elsewhere.

## Important APIs/Data Structures
Important entry points/data structures are functions `__clc_expm1`. `__CLC_FPSIZE` branches specialize half, float, and double behavior. The implementation relies on `__clc_mad`/`__clc_fma` polynomial evaluation for accuracy and contraction control.

## Control Flow
Control flow separates exceptional inputs from the normal path, performs exponent or mantissa range reduction, evaluates a polynomial with libclc arithmetic helpers, then reconstructs and fixes overflow, underflow, sign, and NaN cases.

## Dependencies
It depends on libclc helpers `__clc_rint`, `__clc_fma`, `__clc_mad`, `__clc_ldexp`, `__clc_exp2_fast`, `__clc_fabs`; libclc type, overload, and gentype macros.

## Integration Points
It is included by generic libclc `.cl` builtin files and instantiated through libclc gentype macros for scalar/vector and half/float/double variants.

## Risks
Primary risks are half, float, and double branches can diverge in edge-case behavior; polynomial constants and range-reduction thresholds are accuracy-sensitive.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths; coverage for half, float, and double instantiations; numerical conformance checks around zeros, infinities, NaNs, subnormals, and threshold values.
