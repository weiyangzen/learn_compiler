# Research: sources/llvm-project/libcxx/include/__pstl/cpu_algos/transform.h

## Purpose
Implements shared CPU logic for unary and binary PSTL `transform` across parallel, unsequenced, and serial modes.

## Important APIs/Data Structures
Defines two overloads of `__simd_transform`, plus `__cpu_parallel_transform` and `__cpu_parallel_transform_binary`, both returning optional output iterators.

## Control Flow
Parallel random-access execution partitions the first input range and computes output offsets from brick start distances. Unsequenced execution uses SIMD loops that pass input and output references to assignment lambdas. Fallback paths call `std::transform`.

## Dependencies
Depends on `std::transform`, iterator traits/concepts, execution-policy traits, CPU traits, backend forward declarations, assertions, move utilities, and `optional`.

## Integration Points
Concrete CPU backends inherit these templates for their transform basis. The default backend derives copy, move, replace-copy, and rotate-copy from transform.

## Risks
The unary parallel path ignores the return value from `__cpu_traits::__for_each`; if a backend could return `nullopt`, allocation failure may not propagate there. Offset arithmetic requires random-access iterators and non-overlap assumptions follow standard transform rules.

## Test/Build Signals
Tests should cover unary and binary operations, in-place and separate outputs where permitted, backend failure propagation, iterator fallbacks, and all execution policies.
