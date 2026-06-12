# Research: sources/llvm-project/libclc/clc/lib/generic/math/clc_atanh.inc

## Purpose
Implements `__clc_atanh` for half, float, and double families using logarithmic identities and extended-precision division helpers where required.

## Important APIs/Data Structures
Important entry points/data structures are functions `__clc_atanh`. `__CLC_FPSIZE` branches specialize half, float, and double behavior. Special values are handled explicitly through NaN, infinity, signbit, or unordered predicates.

## Control Flow
Control flow is a compact wrapper around the listed entry point, relying on the surrounding generated generic-type include to instantiate scalar and vector overloads.

## Dependencies
It depends on libclc helpers `__clc_fabs`, `__clc_ep_fast_div`, `__clc_ep_fast_add`, `__clc_ep_fast_sub`, `__clc_ep_ln_hi`, `__clc_copysign`, `__clc_recip_fast`, `__clc_log2_fast`; libclc type, overload, and gentype macros.

## Integration Points
It is included by generic libclc `.cl` builtin files and instantiated through libclc gentype macros for scalar/vector and half/float/double variants.

## Risks
Primary risks are half, float, and double branches can diverge in edge-case behavior; polynomial constants and range-reduction thresholds are accuracy-sensitive; NaN propagation and signed-zero handling are easy to regress.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths; coverage for half, float, and double instantiations; numerical conformance checks around zeros, infinities, NaNs, subnormals, and threshold values.
