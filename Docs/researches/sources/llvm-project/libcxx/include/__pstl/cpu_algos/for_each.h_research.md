# Research: sources/llvm-project/libcxx/include/__pstl/cpu_algos/for_each.h

## Purpose
Implements shared CPU logic for PSTL `for_each` across parallel, unsequenced, and serial execution modes.

## Important APIs/Data Structures
Defines SIMD helper `__simd_for_each` and backend template `__cpu_parallel_for_each<_Backend, _RawExecutionPolicy>`.

## Control Flow
Parallel random-access execution delegates chunking to `__cpu_traits<_Backend>::__for_each`; each chunk invokes the same backend algorithm with the parallel part removed from the execution policy. Unsequenced random-access execution uses a SIMD loop over indexed elements. Other cases call `std::for_each`.

## Dependencies
Depends on `std::for_each`, iterator concepts, execution-policy traits, CPU traits, backend forward declarations, `__empty`, assertions, and `optional`.

## Integration Points
This is one of the core computational basis algorithms for CPU backends and supports default-backend derivations such as fill, replace, and generate.

## Risks
Parallel and unsequenced modes assume user functions obey execution-policy side-effect constraints. Capturing `__func` by value in chunk lambdas can affect mutable function objects.

## Test/Build Signals
Tests should verify invocation count, mutation behavior, iterator category fallback, stateful functors, and behavior under serial, unsequenced, and parallel policies.
