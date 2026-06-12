# Research: sources/llvm-project/libclc/clc/lib/generic/shared/clc_vload_half.inc

## Purpose
Defines half-load helpers that load half data from pointer address spaces and convert to the requested vector width.

## Important APIs/Data Structures
Important entry points/data structures are macros `__CLC_OFFSET`. `__CLC_FPSIZE` branches specialize half, float, and double behavior. `__CLC_SCALAR` gates scalar bodies before vector forms are produced by gentype include machinery. Pointer outputs are part of the API contract and must be correct for all generated address spaces.

## Control Flow
Control flow is controlled by the including source file and preprocessor macros; this fragment contributes declarations or operation bodies to the generated libclc builtin.

## Dependencies
It depends on libclc type, overload, and gentype macros.

## Integration Points
It is included by generic libclc `.cl` builtin files and instantiated through libclc gentype macros for scalar/vector and half/float/double variants.

## Risks
Primary risks are address-space overload generation can silently miss a pointer variant; half, float, and double branches can diverge in edge-case behavior.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths; coverage for half, float, and double instantiations; compile tests for private, local, global, and generic pointer overloads where generated.
