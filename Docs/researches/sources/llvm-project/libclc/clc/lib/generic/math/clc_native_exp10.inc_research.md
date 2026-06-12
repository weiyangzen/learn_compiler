# Research: sources/llvm-project/libclc/clc/lib/generic/math/clc_native_exp10.inc

## Purpose
Defines native base-10 exponential, forwarding to the approximate exp10 implementation contract.

## Important APIs/Data Structures
Important entry points/data structures are functions `__clc_native_exp10`.

## Control Flow
Control flow is a compact wrapper around the listed entry point, relying on the surrounding generated generic-type include to instantiate scalar and vector overloads.

## Dependencies
It depends on libclc helpers `__clc_native_exp2`; libclc type, overload, and gentype macros.

## Integration Points
It is included by generic libclc `.cl` builtin files and instantiated through libclc gentype macros for scalar/vector and half/float/double variants.

## Risks
Primary risks are polynomial constants and range-reduction thresholds are accuracy-sensitive.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths; numerical conformance checks around zeros, infinities, NaNs, subnormals, and threshold values.
