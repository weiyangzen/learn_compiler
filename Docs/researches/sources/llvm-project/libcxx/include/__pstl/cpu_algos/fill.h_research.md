# Research: sources/llvm-project/libcxx/include/__pstl/cpu_algos/fill.h

## Purpose
Implements shared CPU logic for PSTL `fill` across parallel, unsequenced, and ordinary execution modes.

## Important APIs/Data Structures
Defines SIMD helper `__simd_fill_n` and backend template `__cpu_parallel_fill<_Backend, _RawExecutionPolicy>`, returning `optional<__empty>`.

## Control Flow
Parallel random-access execution delegates range partitioning to `__cpu_traits<_Backend>::__for_each` and recursively invokes the same algorithm with the parallel component removed from the policy. Unsequenced random-access execution uses a SIMD-indexed store loop. Other cases call `std::fill`.

## Dependencies
Depends on `std::fill`, iterator concepts, execution-policy traits, `cpu_traits.h`, backend forward declarations, `__empty`, assertions, and `optional`.

## Integration Points
Concrete CPU backends inherit this template for optimized `__fill`; default backend can also derive `fill` from `for_each`.

## Risks
SIMD/nontemporal store macros can expose compiler-specific behavior. The parallel path asserts that inner unsequenced or sequenced calls cannot fail allocation, so backend trait behavior must match that assumption.

## Test/Build Signals
Tests should cover scalar and random-access iterators, all execution policies, empty ranges, nontrivial assignment types, and backend `nullopt` propagation.
