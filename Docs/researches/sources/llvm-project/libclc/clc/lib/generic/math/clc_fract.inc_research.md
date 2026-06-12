# Research: sources/llvm-project/libclc/clc/lib/generic/math/clc_fract.inc

## Purpose
Implements `fract` for generic/private/local/global output pointers, returning the fractional part and storing the integer part.

## Important APIs/Data Structures
Important entry points/data structures are functions `__clc_fract`, `__CLC_FRACT_DEF`; macros `MIN_CONSTANT`, `__CLC_FRACT_DEF(addrspace)`. `__CLC_FPSIZE` branches specialize half, float, and double behavior. Address-space macros generate private/local/global/generic pointer overloads. Special values are handled explicitly through NaN, infinity, signbit, or unordered predicates. Pointer outputs are part of the API contract and must be correct for all generated address spaces.

## Control Flow
Control flow computes the value result and side-channel output together, then the generated address-space wrappers store the pointer result before returning the primary value.

## Dependencies
It depends on libclc helpers `__clc_floor`, `__clc_isinf`; libclc type, overload, and gentype macros.

## Integration Points
It is included by generic libclc `.cl` builtin files and instantiated through libclc gentype macros for scalar/vector and half/float/double variants.

## Risks
Primary risks are address-space overload generation can silently miss a pointer variant; half, float, and double branches can diverge in edge-case behavior.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths; coverage for half, float, and double instantiations; compile tests for private, local, global, and generic pointer overloads where generated.
