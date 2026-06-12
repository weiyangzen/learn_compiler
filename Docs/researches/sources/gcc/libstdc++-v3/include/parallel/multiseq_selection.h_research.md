# Research: sources/gcc/libstdc++-v3/include/parallel/multiseq_selection.h

## Purpose
This header implements rank-based partitioning and selection across multiple sorted sequences. It is the splitting engine behind exact multiway merge partitioning and sampled mergesort partition coordination.

## Important APIs/data structures
- Lexicographic comparators:
  - `_Lexicographic`
  - `_LexicographicReverse`
- Core algorithms:
  - `multiseq_partition(...)`
  - `multiseq_selection<_Tp>(..., __rank, __offset, __comp)`
- Internal arrays:
  - `__ns` for sequence lengths
  - `__a` and `__b` for lower/upper bounds per sequence
  - sampled pivots in `std::vector<std::pair<value, seqno>>`
  - priority queues for skew correction

## Control flow
- Both algorithms compute sequence lengths, total element count, and a padded search-space length derived from a power-of-two bound.
- They initialize conceptual partition bounds per sequence, then iteratively refine them by halving stride `__n`.
- Refinement uses the current maximum left-edge value to decide whether each sequence moves its lower or upper bound.
- If the resulting global left-size is skewed relative to the target rank, a priority queue moves boundaries left or right while respecting lexicographic tie rules.
- `multiseq_partition` outputs iterator offsets per sequence.
- `multiseq_selection` returns the selected value and computes `__offset` within its equal-key run.

## Dependencies
- `<vector>`
- `<queue>`
- `<bits/stl_algo.h>`

## Integration points
- `multiway_merge.h` exact splitting uses `multiseq_partition`.
- `multiway_mergesort.h` exact consistent splitting also uses `multiseq_partition`.
- The tie-breaking logic is essential for stable multiway operations built above it.

## Risks
- The algorithm is subtle and index-heavy; off-by-one or tie-breaking errors would corrupt global rank partitioning.
- Assumes non-empty sequences for partitioning paths documented in comments.
- `multiseq_selection` throws `std::exception()` for invalid rank/input rather than a more descriptive error type.

## Test/build signals
- Assertion builds check nonzero sequence counts, valid ranks, and non-empty partition inputs.
- High-value tests should cover duplicate keys across many sequences because equal-key border handling is a primary complexity point.
