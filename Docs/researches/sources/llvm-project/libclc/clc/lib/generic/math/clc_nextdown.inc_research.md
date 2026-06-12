# Research: sources/llvm-project/libclc/clc/lib/generic/math/clc_nextdown.inc

## Purpose
Implements `nextdown`, stepping one representable value toward negative infinity.

## Important APIs/Data Structures
Important entry points/data structures are functions `__clc_nextdown`. Special values are handled explicitly through NaN, infinity, signbit, or unordered predicates.

## Control Flow
Control flow handles equality and NaN cases first, then increments or decrements the integer representation according to sign and requested direction before bitcasting back to the floating type.

## Dependencies
It depends on libclc helpers `__clc_isnan`; libclc type, overload, and gentype macros.

## Integration Points
It is included by generic libclc `.cl` builtin files and instantiated through libclc gentype macros for scalar/vector and half/float/double variants.

## Risks
Primary risks are NaN propagation and signed-zero handling are easy to regress.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths; numerical conformance checks around zeros, infinities, NaNs, subnormals, and threshold values.
