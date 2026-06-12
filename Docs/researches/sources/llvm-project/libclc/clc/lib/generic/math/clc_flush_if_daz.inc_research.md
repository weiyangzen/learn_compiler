# Research: sources/llvm-project/libclc/clc/lib/generic/math/clc_flush_if_daz.inc

## Purpose
Provides a denormals-are-zero helper that flushes subnormal inputs according to the compiled floating-point type.

## Important APIs/Data Structures
Important entry points/data structures are functions `__CLC_GENTYPE_EXPBITS`; macros `__CLC_GENTYPE_EXPBITS`, `__CLC_GENTYPE_MANTBITS`, `__CLC_GENTYPE_SIGNBIT`. `__CLC_FPSIZE` branches specialize half, float, and double behavior. The implementation uses `__clc_select` or ternary selection for vector-lane-safe conditional results.

## Control Flow
Control flow is branch-heavy for numerical correctness: it selects type-specific constants, separates normal and exceptional inputs, and uses polynomial or builtin operations only after the input is in the expected range.

## Dependencies
It depends on libclc helpers `__clc_flush_if_daz`, `__clc_fabs`, `__clc_select`, `__clc_copysign`, `__clc_canonicalize`; libclc type, overload, and gentype macros.

## Integration Points
It is included by generic libclc `.cl` builtin files and instantiated through libclc gentype macros for scalar/vector and half/float/double variants.

## Risks
Primary risks are half, float, and double branches can diverge in edge-case behavior.

## Test/Build Signals
Test/build signals include successful libclc device-library compilation for all enabled vector widths; coverage for half, float, and double instantiations.
