# Research: sources/llvm-project/libclc/clc/lib/generic/math/clc_log_base.inc

## Purpose
Provides shared logarithm kernels for natural, base-2, and base-10 variants using range reduction and polynomial approximation.

## Important APIs/Data Structures
Important entry points/data structures are functions `__clc_log`. `__CLC_FPSIZE` branches specialize half, float, and double behavior. `__CLC_SCALAR` gates scalar bodies before vector forms are produced by gentype include machinery. The implementation relies on `__clc_mad`/`__clc_fma` polynomial evaluation for accuracy and contraction control. Special values are handled explicitly through NaN, infinity, signbit, or unordered predicates.

## Control Flow
Control flow separates exceptional inputs from the normal path, performs exponent or mantissa range reduction, evaluates a polynomial with libclc arithmetic helpers, then reconstructs and fixes overflow, underflow, sign, and NaN cases.

## Dependencies
It depends on libclc helpers `__clc_log2`, `__clc_log10`, `__clc_as_uint`, `__clc_fabs`, `__clc_mad`, `__clc_as_int`, `__clc_frexp`, `__clc_ldexp`; libclc type, overload, and gentype macros.

## Integration Points
It is included by generic libclc `.cl` builtin files and instantiated through libclc gentype macros for scalar/vector and half/float/double variants.

## Risks
Primary risks are half, float, and double branches can diverge in edge-case behavior; polynomial constants and range-reduction thresholds are accuracy-sensitive; NaN propagation and signed-zero handling are easy to regress.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths; coverage for half, float, and double instantiations; numerical conformance checks around zeros, infinities, NaNs, subnormals, and threshold values.
