# Research: sources/llvm-project/libclc/clc/lib/generic/math/clc_remquo_stret.inc

## Purpose
Implements the core remainder-with-quotient algorithm using scaled iterative quotient extraction.

## Important APIs/Data Structures
Important entry points/data structures are functions `__clc_remquo_stret`; macros `__CLC_REMQUO_EVAL_TYPE`, `__CLC_CONVERT_REMQUO_EVAL_TYPE`, `__CLC_S_EVAL_TYPE`, `__CLC_CONVERT_S_EVAL_TYPE`. `__CLC_FPSIZE` branches specialize half, float, and double behavior. `__CLC_SCALAR` gates scalar bodies before vector forms are produced by gentype include machinery. The implementation relies on `__clc_mad`/`__clc_fma` polynomial evaluation for accuracy and contraction control. Special values are handled explicitly through NaN, infinity, signbit, or unordered predicates.

## Control Flow
Control flow normalizes magnitudes, iteratively extracts quotient chunks, adjusts the remainder to the required half-open interval, restores signs, and returns or stores quotient bits.

## Dependencies
It depends on libclc helpers `__clc_fabs`, `__clc_frexp`, `__clc_ldexp`, `__clc_recip_fast`, `__clc_rint`, `__clc_mad`, `__clc_fma`, `__clc_signbit`; libclc type, overload, and gentype macros.

## Integration Points
It is included by generic libclc `.cl` builtin files and instantiated through libclc gentype macros for scalar/vector and half/float/double variants.

## Risks
Primary risks are half, float, and double branches can diverge in edge-case behavior; polynomial constants and range-reduction thresholds are accuracy-sensitive; NaN propagation and signed-zero handling are easy to regress.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths; coverage for half, float, and double instantiations; numerical conformance checks around zeros, infinities, NaNs, subnormals, and threshold values.
