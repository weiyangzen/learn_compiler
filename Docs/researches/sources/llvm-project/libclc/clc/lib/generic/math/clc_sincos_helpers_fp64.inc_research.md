# Research: sources/llvm-project/libclc/clc/lib/generic/math/clc_sincos_helpers_fp64.inc

## Purpose
Provides double-precision sine, cosine, tangent, and pi/2 reduction helpers.

## Important APIs/Data Structures
Important entry points/data structures are functions `__clc_sincos_reduced_eval`, `__clc_sincospi_reduced_eval`, `__clc_tan_reduced_eval`, `__clc_sincos_piby4`, `__clc_remainder_piby2_small`, `__clc_remainder_piby2_large`, `__clc_argReductionS`. `__CLC_SCALAR` gates scalar bodies before vector forms are produced by gentype include machinery. The implementation relies on `__clc_mad`/`__clc_fma` polynomial evaluation for accuracy and contraction control. Pointer outputs are part of the API contract and must be correct for all generated address spaces.

## Control Flow
Control flow first reduces the argument into a small interval, chooses quadrant/sign corrections, evaluates minimax polynomials for sine/cosine or tangent, and reconstructs the final lane values.

## Dependencies
It depends on libclc helpers `__clc_mad`, `__clc_ep_sqr`, `__clc_ep_make_pair`, `__clc_ep_fast_add`, `__clc_ep_mul`, `__clc_ep_fast_recip`, `__clc_fma`, `__clc_rint`; libclc type, overload, and gentype macros.

## Integration Points
It is included by generic libclc `.cl` builtin files and instantiated through libclc gentype macros for scalar/vector and half/float/double variants.

## Risks
Primary risks are polynomial constants and range-reduction thresholds are accuracy-sensitive.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths; numerical conformance checks around zeros, infinities, NaNs, subnormals, and threshold values.
