# Research: sources/llvm-project/libclc/clc/lib/generic/math/clc_pow_base.inc

## Purpose
Provides the shared implementation for `pow`, `powr`, and `pown`, combining log/exp evaluation with OpenCL edge-case fixups.

## Important APIs/Data Structures
Important entry points/data structures are functions `exp`, `is_even_integer`, `is_odd_integer`, `fast_expylnx`, `__clc_pow`, `__clc_pow_fast`, `__clc_powr`, `__clc_powr_fast`, `pown_fixup`, `__clc_pown`. `__CLC_FPSIZE` branches specialize half, float, and double behavior. `__CLC_SCALAR` gates scalar bodies before vector forms are produced by gentype include machinery. Special values are handled explicitly through NaN, infinity, signbit, or unordered predicates.

## Control Flow
Control flow separates exceptional inputs from the normal path, performs exponent or mantissa range reduction, evaluates a polynomial with libclc arithmetic helpers, then reconstructs and fixes overflow, underflow, sign, and NaN cases.

## Dependencies
It depends on libclc helpers `__clc_trunc`, `__clc_fabs`, `__clc_exp2`, `__clc_log2`, `__clc_ep_exp`, `__clc_ep_mul_overflow`, `__clc_ep_ln`, `__clc_copysign`; libclc type, overload, and gentype macros.

## Integration Points
It is included by generic libclc `.cl` builtin files and instantiated through libclc gentype macros for scalar/vector and half/float/double variants.

## Risks
Primary risks are half, float, and double branches can diverge in edge-case behavior; polynomial constants and range-reduction thresholds are accuracy-sensitive; NaN propagation and signed-zero handling are easy to regress.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths; coverage for half, float, and double instantiations; numerical conformance checks around zeros, infinities, NaNs, subnormals, and threshold values.
