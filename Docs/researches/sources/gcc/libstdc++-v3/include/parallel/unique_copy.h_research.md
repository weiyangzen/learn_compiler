# Research: sources/gcc/libstdc++-v3/include/parallel/unique_copy.h

## Purpose
This file implements a parallel version of `std::unique_copy` for random-access ranges by splitting the input, counting unique boundaries per block, and then copying into precomputed output positions.

## Important APIs/Data Structures
- `__parallel_unique_copy(_IIter, _IIter, _OutputIterator, _BinaryPredicate)`
- Convenience overload without explicit predicate.
- Temporary arrays:
  - `__borders` for block partitioning
  - `__counter` for per-block unique counts

## Control Flow
1. The function computes the input size and exits early on empty input.
2. It starts an OpenMP region and divides the range into `__num_threads + 1` pieces, with thread 0 handling the first piece and the final leftover piece.
3. Thread 0 immediately writes the first block’s unique elements, including the first input element.
4. Other threads count how many unique outputs their blocks will contribute by comparing each element to its predecessor.
5. After a barrier, each thread computes its output start offset from prior counters.
6. Thread 0 also processes the final leftover block.
7. The result iterator is formed by summing all counters.

## Dependencies
- `parallel/parallel.h` for thread helpers and splitting utilities.
- `parallel/multiseq_selection.h` is included but not used directly in this file’s visible code.
- Uses standard `std::equal_to` in the convenience overload.

## Integration Points
- Acts as the internal backend for parallel-mode `unique_copy`.
- Requires that adjacent duplicate detection be meaningful across block boundaries, so each block compares against the prior input element.

## Risks
- The function allocates `__counter` but does not visibly free it in the shown code, which suggests a memory leak risk.
- It assumes random-access arithmetic on both input and output iterators.
- Stability is preserved, but correctness depends on handling cross-block predecessor comparisons exactly.

## Test/Build Signals
- OpenMP parallelization is central to the implementation.
- Good tests should cover all-equal ranges, no-duplicate ranges, duplicates crossing block borders, and empty/single-element inputs.
- The apparent missing `delete[] __counter` is a concrete code-health signal worth verifying elsewhere.
