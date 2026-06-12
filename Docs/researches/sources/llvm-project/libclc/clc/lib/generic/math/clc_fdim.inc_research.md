# Research: sources/llvm-project/libclc/clc/lib/generic/math/clc_fdim.inc

## Purpose
Implements positive-difference `fdim`, returning `x - y` when `x > y` and positive zero otherwise while preserving NaN propagation.

## Important APIs/Data Structures
Important entry points/data structures are functions `__clc_fdim`. Special values are handled explicitly through NaN, infinity, signbit, or unordered predicates.

## Control Flow
Control flow is a compact wrapper around the listed entry point, relying on the surrounding generated generic-type include to instantiate scalar and vector overloads.

## Dependencies
It depends on libclc helpers `__clc_isunordered`; libclc type, overload, and gentype macros.

## Integration Points
It is included by generic libclc `.cl` builtin files and instantiated through libclc gentype macros for scalar/vector and half/float/double variants.

## Risks
Primary risks are macro-expanded code can compile for one type or vector width while failing for another.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths.
