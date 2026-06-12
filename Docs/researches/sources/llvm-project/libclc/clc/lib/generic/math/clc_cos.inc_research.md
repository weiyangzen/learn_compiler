# Research: sources/llvm-project/libclc/clc/lib/generic/math/clc_cos.inc

## Purpose
Defines the public generic `__clc_cos` wrapper in terms of the shared sine/cosine evaluator and selects the cosine component.

## Important APIs/Data Structures
Important entry points/data structures are functions `__clc_cos`.

## Control Flow
Control flow delegates argument reduction and paired sine/cosine evaluation to shared helpers, then selects either the sine or cosine field from the returned pair.

## Dependencies
It depends on libclc helpers `__clc_sincos`; libclc type, overload, and gentype macros.

## Integration Points
It is included by generic libclc `.cl` builtin files and instantiated through libclc gentype macros for scalar/vector and half/float/double variants.

## Risks
Primary risks are polynomial constants and range-reduction thresholds are accuracy-sensitive.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths; numerical conformance checks around zeros, infinities, NaNs, subnormals, and threshold values.
