# Research: sources/llvm-project/libclc/clc/lib/generic/math/clc_ep.inc

## Purpose
Implements libclc extended-precision pair arithmetic used by higher-accuracy elementary functions such as exp, log, pow, tanh, and atanh.

## Important APIs/Data Structures
Important entry points/data structures are functions `ep_high_fp_bits`, `__clc_ep_absv`, `__clc_ep_neg`, `__clc_ep_conditional_sign_match`, `__clc_ep_make_pair`, `__clc_ep_fast_add`, `__clc_ep_normalize`, `__clc_ep_normalize_overflow`, `__clc_ep_fast_sub`, `__clc_ep_add`; macros `__CLC_EP_INT_PAIR`; struct types `__CLC_XCONCAT`. `__CLC_FPSIZE` branches specialize half, float, and double behavior. The implementation relies on `__clc_mad`/`__clc_fma` polynomial evaluation for accuracy and contraction control. Special values are handled explicitly through NaN, infinity, signbit, or unordered predicates.

## Control Flow
Control flow builds double-component arithmetic from error-free transforms: operations compute high parts, derive low residuals with FMA or split operands, normalize pairs, and use overflow-aware variants where reconstruction may exceed finite range.

## Dependencies
It depends on libclc helpers `__clc_signbit`, `__clc_isinf`, `__clc_fma`, `__clc_ldexp`, `__clc_recip_fast`, `__clc_sqrt_fast`, `__clc_div_fast`, `__clc_exp`; libclc type, overload, and gentype macros.

## Integration Points
It is included by generic libclc `.cl` builtin files and instantiated through libclc gentype macros for scalar/vector and half/float/double variants.

## Risks
Primary risks are half, float, and double branches can diverge in edge-case behavior; error-free transform residuals must stay normalized across FMA and non-FMA targets.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths; coverage for half, float, and double instantiations.
