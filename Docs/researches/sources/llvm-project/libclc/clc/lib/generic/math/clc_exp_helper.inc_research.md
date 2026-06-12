# Research: sources/llvm-project/libclc/clc/lib/generic/math/clc_exp_helper.inc

## Purpose
Provides a shared reduced exponential polynomial helper consumed by exp-family implementations.

## Important APIs/Data Structures
Important entry points/data structures are functions `__clc_exp_helper`. Special values are handled explicitly through NaN, infinity, signbit, or unordered predicates.

## Control Flow
Control flow is a compact wrapper around the listed entry point, relying on the surrounding generated generic-type include to instantiate scalar and vector overloads.

## Dependencies
It depends on libclc helpers `__clc_fma`, `__clc_ldexp`, `__clc_isnan`; libclc type, overload, and gentype macros.

## Integration Points
It is included by generic libclc `.cl` builtin files and instantiated through libclc gentype macros for scalar/vector and half/float/double variants.

## Risks
Primary risks are polynomial constants and range-reduction thresholds are accuracy-sensitive; NaN propagation and signed-zero handling are easy to regress.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths; numerical conformance checks around zeros, infinities, NaNs, subnormals, and threshold values.
