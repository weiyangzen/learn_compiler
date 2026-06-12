# Research: sources/llvm-project/libclc/clc/lib/generic/math/clc_sincos.inc

## Purpose
Implements `sincos` wrappers, returning sine and writing cosine through address-space-qualified pointers.

## Important APIs/Data Structures
Important entry points/data structures are functions `__clc_sincos`, `__CLC_SINCOS_DEF`; macros `__CLC_SINCOS_DEF(addrspace)`. `__CLC_FPSIZE` branches specialize half, float, and double behavior. Address-space macros generate private/local/global/generic pointer overloads. The implementation uses `__clc_select` or ternary selection for vector-lane-safe conditional results. Special values are handled explicitly through NaN, infinity, signbit, or unordered predicates.

## Control Flow
Control flow computes the value result and side-channel output together, then the generated address-space wrappers store the pointer result before returning the primary value.

## Dependencies
It depends on libclc helpers `__clc_select`, `__clc_isinf`, `__clc_fabs`, `__clc_argReductionS`, `__clc_sincos_reduced_eval`; libclc type, overload, and gentype macros.

## Integration Points
It is included by generic libclc `.cl` builtin files and instantiated through libclc gentype macros for scalar/vector and half/float/double variants.

## Risks
Primary risks are address-space overload generation can silently miss a pointer variant; half, float, and double branches can diverge in edge-case behavior; polynomial constants and range-reduction thresholds are accuracy-sensitive; NaN propagation and signed-zero handling are easy to regress.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths; coverage for half, float, and double instantiations; numerical conformance checks around zeros, infinities, NaNs, subnormals, and threshold values; compile tests for private, local, global, and generic pointer overloads where generated.
