# Research: sources/gcc/libstdc++-v3/include/parallel/list_partition.h

## Purpose
This header partitions single-pass or input-iterator ranges into approximately equal parts using one traversal. It is designed for cases where random-access splitting is unavailable.

## Important APIs/data structures
- `__shrink_and_double`
- `__shrink`
- `list_partition(...)`
- Oversampled splitter storage: `std::vector<_IIter> __os_starts`

## Control flow
- `list_partition` optionally converts `oversampling == 0` into an adaptive doubling strategy.
- It walks the input once while invoking a supplied functor on each visited element.
- Oversampled boundary candidates are collected at growing distance intervals.
- When the oversampling buffer fills before the input ends, it either shrinks ranges or doubles oversampling capacity.
- After traversal, it converts oversampled starts into `num_parts` final starts and lengths, then corrects the last part length for a partially consumed terminal chunk.

## Dependencies
- `parallel/parallel.h`
- `<vector>`

## Integration points
- Intended for parallel algorithms operating on non-random-access ranges.
- Exposes both part-start iterators and approximate lengths to upstream scheduling code.

## Risks
- Accuracy depends on oversampling and the adaptive shrink/double heuristic.
- The helper mutates oversampling state in-place, so off-by-one mistakes here would affect all computed boundaries.
- The supplied functor executes during partitioning, so callers must ensure it is safe to run during this discovery pass.

## Test/build signals
- No local assertions.
- Runtime validation should check both part boundary balance and correctness of reported total length.
