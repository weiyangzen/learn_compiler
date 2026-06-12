# Research: sources/llvm-project/libclc/clc/lib/generic/math/clc_sincos_helpers.inc

## Purpose
Provides single-precision sine, cosine, tangent, and argument-reduction helpers, including small and large range-reduction paths.

## Important APIs/Data Structures
Important entry points/data structures are functions `__clc_sincos_reduced_eval`, `__clc_sincospi_reduced_eval`, `__clc_sincos_piby4`, `__clc_tanf_piby4`, `__clc_fullMulS`, `__clc_removePi2S`, `__clc_argReductionSmallS`, `__clc_argReductionLargeS`, `__clc_argReductionS`. `__CLC_SCALAR` gates scalar bodies before vector forms are produced by gentype include machinery. The implementation relies on `__clc_mad`/`__clc_fma` polynomial evaluation for accuracy and contraction control. Pointer outputs are part of the API contract and must be correct for all generated address spaces.

## Control Flow
Control flow first reduces the argument into a small interval, chooses quadrant/sign corrections, evaluates minimax polynomials for sine/cosine or tangent, and reconstructs the final lane values.

## Dependencies
It depends on libclc helpers `__clc_mad`, `__clc_native_divide`, `__clc_fma`, `__clc_rint`, `__clc_frexp`, `__clc_ldexp`, `__clc_clz`; libclc type, overload, and gentype macros.

## Integration Points
It is included by generic libclc `.cl` builtin files and instantiated through libclc gentype macros for scalar/vector and half/float/double variants.

## Risks
Primary risks are polynomial constants and range-reduction thresholds are accuracy-sensitive.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths; numerical conformance checks around zeros, infinities, NaNs, subnormals, and threshold values.
