# Research: sources/llvm-project/libclc/clc/lib/generic/math/clc_lgamma_r.inc

## Purpose
Defines address-space overloads for `lgamma_r`, calling the struct-return implementation and storing the gamma sign.

## Important APIs/Data Structures
Important entry points/data structures are functions `__CLC_LGAMMA_R_DEF`; macros `__CLC_LGAMMA_R_DEF(addrspace)`. `__CLC_SCALAR` gates scalar bodies before vector forms are produced by gentype include machinery. Address-space macros generate private/local/global/generic pointer overloads. Pointer outputs are part of the API contract and must be correct for all generated address spaces.

## Control Flow
Control flow computes the value result and side-channel output together, then the generated address-space wrappers store the pointer result before returning the primary value.

## Dependencies
It depends on libclc helpers `__clc_lgamma_r`, `__clc_lgamma_r_stret`; libclc type, overload, and gentype macros.

## Integration Points
It is included by generic libclc `.cl` builtin files and instantiated through libclc gentype macros for scalar/vector and half/float/double variants.

## Risks
Primary risks are address-space overload generation can silently miss a pointer variant; polynomial constants and range-reduction thresholds are accuracy-sensitive.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths; numerical conformance checks around zeros, infinities, NaNs, subnormals, and threshold values; compile tests for private, local, global, and generic pointer overloads where generated.
