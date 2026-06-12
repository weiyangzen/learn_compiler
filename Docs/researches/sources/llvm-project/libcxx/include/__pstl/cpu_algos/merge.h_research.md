# Research: sources/llvm-project/libcxx/include/__pstl/cpu_algos/merge.h

## Purpose
Implements shared CPU logic for PSTL `merge`, using backend-provided range partitioning when random-access ranges make parallel merge possible.

## Important APIs/Data Structures
Defines `__cpu_parallel_merge<_Backend, _RawExecutionPolicy>`, which returns `optional<_ForwardOutIterator>`.

## Control Flow
For parallel execution with random-access input and output iterators, it calls `__cpu_traits<_Backend>::__merge` with a leaf merge lambda that recursively invokes a non-parallel policy backend merge. On success it returns the advanced output iterator. Otherwise it falls back to `std::merge`.

## Dependencies
Depends on `std::merge`, iterator concepts, execution-policy traits, CPU traits, backend forward declarations, assertions, move utilities, and `optional`.

## Integration Points
Concrete CPU backends inherit this template and supply the actual split/merge scheduling through `__cpu_traits`.

## Risks
The success return computes `result + total_size`, requiring random-access output in the parallel path. A diagnostic string says "unsed/sed", a typo but not a behavioral issue. Stable ordering depends on leaf merge consistency.

## Test/Build Signals
Tests should cover empty ranges, uneven sizes, duplicates, custom comparators, output iterator category fallback, and backend `nullopt` handling.
