# Research: sources/llvm-project/libclc/clc/lib/generic/math/clc_hypot.inc

## Purpose
Implements hypotenuse calculation with scaling to avoid avoidable overflow and underflow in `sqrt(x*x + y*y)`.

## Important APIs/Data Structures
Important entry points/data structures are functions `sqrt`, `__clc_hypot`. `__CLC_FPSIZE` branches specialize half, float, and double behavior. The implementation relies on `__clc_mad`/`__clc_fma` polynomial evaluation for accuracy and contraction control. Special values are handled explicitly through NaN, infinity, signbit, or unordered predicates.

## Control Flow
Control flow is a compact wrapper around the listed entry point, relying on the surrounding generated generic-type include to instantiate scalar and vector overloads.

## Dependencies
It depends on libclc helpers `__clc_fabs`, `__clc_fmax`, `__clc_frexp_exp`, `__clc_ldexp`, `__clc_sqrt_fast`, `__clc_mad`, `__clc_isinf`, `__clc_isunordered`; libclc type, overload, and gentype macros.

## Integration Points
It is included by generic libclc `.cl` builtin files and instantiated through libclc gentype macros for scalar/vector and half/float/double variants.

## Risks
Primary risks are half, float, and double branches can diverge in edge-case behavior; polynomial constants and range-reduction thresholds are accuracy-sensitive; NaN propagation and signed-zero handling are easy to regress.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths; coverage for half, float, and double instantiations; numerical conformance checks around zeros, infinities, NaNs, subnormals, and threshold values.
