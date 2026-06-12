# Research: sources/llvm-project/libclc/clc/lib/generic/math/clc_tanh.inc

## Purpose
Implements hyperbolic tangent with small, medium, and saturation paths.

## Important APIs/Data Structures
Important entry points/data structures are functions `__clc_tanh_small`, `__clc_tanh_large`, `__clc_tanh`. `__CLC_FPSIZE` branches specialize half, float, and double behavior. The implementation relies on `__clc_mad`/`__clc_fma` polynomial evaluation for accuracy and contraction control.

## Control Flow
Control flow is a compact wrapper around the listed entry point, relying on the surrounding generated generic-type include to instantiate scalar and vector overloads.

## Dependencies
It depends on libclc helpers `__clc_mad`, `__clc_exp`, `__clc_recip_fast`, `__clc_fabs`, `__clc_copysign`, `__clc_ep_exp_extended`, `__clc_ep_make_pair`, `__clc_ep_recip`; libclc type, overload, and gentype macros.

## Integration Points
It is included by generic libclc `.cl` builtin files and instantiated through libclc gentype macros for scalar/vector and half/float/double variants.

## Risks
Primary risks are half, float, and double branches can diverge in edge-case behavior; polynomial constants and range-reduction thresholds are accuracy-sensitive.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths; coverage for half, float, and double instantiations; numerical conformance checks around zeros, infinities, NaNs, subnormals, and threshold values.
