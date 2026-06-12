# Research: sources/llvm-project/libclc/clc/lib/generic/math/clc_frexp_builtin.inc

## Purpose
Implements `frexp` by forwarding to available compiler builtins for the active floating-point type.

## Important APIs/Data Structures
Important entry points/data structures are functions `__clc_frexp`. `__CLC_FPSIZE` branches specialize half, float, and double behavior. `__CLC_SCALAR` gates scalar bodies before vector forms are produced by gentype include machinery. Pointer outputs are part of the API contract and must be correct for all generated address spaces.

## Control Flow
Control flow is a compact wrapper around the listed entry point, relying on the surrounding generated generic-type include to instantiate scalar and vector overloads.

## Dependencies
It depends on compiler builtins; libclc type, overload, and gentype macros.

## Integration Points
It is included by generic libclc `.cl` builtin files and instantiated through libclc gentype macros for scalar/vector and half/float/double variants.

## Risks
Primary risks are half, float, and double branches can diverge in edge-case behavior; polynomial constants and range-reduction thresholds are accuracy-sensitive.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths; coverage for half, float, and double instantiations; numerical conformance checks around zeros, infinities, NaNs, subnormals, and threshold values.
