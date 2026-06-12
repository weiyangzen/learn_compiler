# Research: sources/llvm-project/libclc/clc/lib/generic/math/clc_mad.inc

## Purpose
Defines `__clc_mad` as the fused or contracted multiply-add hook used throughout libclc math polynomial code.

## Important APIs/Data Structures
Important entry points/data structures are functions `__clc_mad`. The implementation relies on `__clc_mad`/`__clc_fma` polynomial evaluation for accuracy and contraction control.

## Control Flow
Control flow is a compact wrapper around the listed entry point, relying on the surrounding generated generic-type include to instantiate scalar and vector overloads.

## Dependencies
It depends on libclc type, overload, and gentype macros.

## Integration Points
It is included by generic libclc `.cl` builtin files and instantiated through libclc gentype macros for scalar/vector and half/float/double variants.

## Risks
Primary risks are macro-expanded code can compile for one type or vector width while failing for another.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths.
