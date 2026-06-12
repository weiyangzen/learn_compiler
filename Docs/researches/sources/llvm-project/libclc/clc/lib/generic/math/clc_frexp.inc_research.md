# Research: sources/llvm-project/libclc/clc/lib/generic/math/clc_frexp.inc

## Purpose
Implements software `frexp` decomposition into normalized fraction and exponent for targets without direct builtin coverage.

## Important APIs/Data Structures
Important entry points/data structures are functions `__clc_frexp`. `__CLC_FPSIZE` branches specialize half, float, and double behavior. The implementation uses `__clc_select` or ternary selection for vector-lane-safe conditional results. Special values are handled explicitly through NaN, infinity, signbit, or unordered predicates.

## Control Flow
Control flow computes the value result and side-channel output together, then the generated address-space wrappers store the pointer result before returning the primary value.

## Dependencies
It depends on direct includes `clc/utils.h`; libclc helpers `__clc_select`, `__clc_isinf`, `__clc_isnan`; libclc type, overload, and gentype macros.

## Integration Points
It is included by generic libclc `.cl` builtin files and instantiated through libclc gentype macros for scalar/vector and half/float/double variants.

## Risks
Primary risks are half, float, and double branches can diverge in edge-case behavior; polynomial constants and range-reduction thresholds are accuracy-sensitive; NaN propagation and signed-zero handling are easy to regress.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths; coverage for half, float, and double instantiations; numerical conformance checks around zeros, infinities, NaNs, subnormals, and threshold values.
