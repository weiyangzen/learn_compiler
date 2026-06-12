# Research: sources/llvm-project/libclc/clc/lib/generic/math/clc_trigpi_helpers.inc

## Purpose
Provides argument reduction for trig functions whose input is scaled by pi.

## Important APIs/Data Structures
Important entry points/data structures are functions `__clc_piArgReductionS`. The implementation relies on `__clc_mad`/`__clc_fma` polynomial evaluation for accuracy and contraction control. Pointer outputs are part of the API contract and must be correct for all generated address spaces.

## Control Flow
Control flow is a compact wrapper around the listed entry point, relying on the surrounding generated generic-type include to instantiate scalar and vector overloads.

## Dependencies
It depends on libclc helpers `__clc_fract`, `__clc_rint`, `__clc_mad`; libclc type, overload, and gentype macros.

## Integration Points
It is included by generic libclc `.cl` builtin files and instantiated through libclc gentype macros for scalar/vector and half/float/double variants.

## Risks
Primary risks are macro-expanded code can compile for one type or vector width while failing for another.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths.
