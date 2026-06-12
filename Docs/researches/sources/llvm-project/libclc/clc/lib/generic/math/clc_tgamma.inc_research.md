# Research: sources/llvm-project/libclc/clc/lib/generic/math/clc_tgamma.inc

## Purpose
Implements gamma using recurrence for small magnitudes and Stirling/reflection formulas for large or negative inputs.

## Important APIs/Data Structures
Important entry points/data structures are functions `__clc_fract`, `__clc_tgamma`. `__CLC_FPSIZE` branches specialize half, float, and double behavior. `__CLC_SCALAR` gates scalar bodies before vector forms are produced by gentype include machinery. The implementation relies on `__clc_mad`/`__clc_fma` polynomial evaluation for accuracy and contraction control. Special values are handled explicitly through NaN, infinity, signbit, or unordered predicates.

## Control Flow
Control flow partitions inputs by sign and magnitude, uses recurrence to move small values into approximation intervals, applies polynomial or asymptotic formulas, and handles poles, reflection, infinity, and NaN cases.

## Dependencies
It depends on libclc helpers `__clc_fract_is_zero`, `__clc_trunc`, `__clc_fabs`, `__clc_mad`, `__clc_copysign`, `__clc_powr`, `__clc_exp`, `__clc_recip_fast`; libclc type, overload, and gentype macros.

## Integration Points
It is included by generic libclc `.cl` builtin files and instantiated through libclc gentype macros for scalar/vector and half/float/double variants.

## Risks
Primary risks are half, float, and double branches can diverge in edge-case behavior; polynomial constants and range-reduction thresholds are accuracy-sensitive; NaN propagation and signed-zero handling are easy to regress.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths; coverage for half, float, and double instantiations; numerical conformance checks around zeros, infinities, NaNs, subnormals, and threshold values.
