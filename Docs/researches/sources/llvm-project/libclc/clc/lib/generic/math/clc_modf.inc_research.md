# Research: sources/llvm-project/libclc/clc/lib/generic/math/clc_modf.inc

## Purpose
Implements `modf` for multiple pointer address spaces, storing the integral part and returning the fractional part.

## Important APIs/Data Structures
Important entry points/data structures are functions `__clc_modf`, `__CLC_MODF_DEF`; macros `__CLC_MODF_DEF(addrspace)`. Address-space macros generate private/local/global/generic pointer overloads. Special values are handled explicitly through NaN, infinity, signbit, or unordered predicates. Pointer outputs are part of the API contract and must be correct for all generated address spaces.

## Control Flow
Control flow computes the value result and side-channel output together, then the generated address-space wrappers store the pointer result before returning the primary value.

## Dependencies
It depends on libclc helpers `__clc_trunc`, `__clc_copysign`, `__clc_isinf`; libclc type, overload, and gentype macros.

## Integration Points
It is included by generic libclc `.cl` builtin files and instantiated through libclc gentype macros for scalar/vector and half/float/double variants.

## Risks
Primary risks are address-space overload generation can silently miss a pointer variant.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths; compile tests for private, local, global, and generic pointer overloads where generated.
