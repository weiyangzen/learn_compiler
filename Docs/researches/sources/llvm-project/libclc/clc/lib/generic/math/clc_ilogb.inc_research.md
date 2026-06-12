# Research: sources/llvm-project/libclc/clc/lib/generic/math/clc_ilogb.inc

## Purpose
Implements integer exponent extraction for `ilogb`, including special encodings for zero, NaN, and infinity.

## Important APIs/Data Structures
Important entry points/data structures are functions `__clc_ilogb`. The implementation uses `__clc_select` or ternary selection for vector-lane-safe conditional results. Special values are handled explicitly through NaN, infinity, signbit, or unordered predicates.

## Control Flow
Control flow is a compact wrapper around the listed entry point, relying on the surrounding generated generic-type include to instantiate scalar and vector overloads.

## Dependencies
It depends on libclc helpers `__clc_frexp_exp`, `__clc_select`, `__clc_isnan`, `__clc_isinf`; libclc type, overload, and gentype macros.

## Integration Points
It is included by generic libclc `.cl` builtin files and instantiated through libclc gentype macros for scalar/vector and half/float/double variants.

## Risks
Primary risks are polynomial constants and range-reduction thresholds are accuracy-sensitive; NaN propagation and signed-zero handling are easy to regress.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths; numerical conformance checks around zeros, infinities, NaNs, subnormals, and threshold values.
