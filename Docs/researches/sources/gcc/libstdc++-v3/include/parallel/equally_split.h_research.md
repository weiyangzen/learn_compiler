# Research: sources/gcc/libstdc++-v3/include/parallel/equally_split.h

## Purpose
This header implements simple deterministic partitioning helpers that divide a logical range into nearly equal chunks. It is a core utility for OpenMP work partitioning and exact splitting in several parallel algorithms.

## Important APIs/data structures
- `__equally_split(_DifferenceType __n, _ThreadIndex __num_threads, _OutputIterator __s)`: emits split boundaries `[0, ..., n]`.
- `__equally_split_point(_DifferenceType __n, _ThreadIndex __num_threads, _ThreadIndex __thread_no)`: computes one boundary directly.

## Control flow
- Both routines compute `chunk_length = n / num_threads` and `num_longer_chunks = n % num_threads`.
- The first `num_longer_chunks` partitions receive one extra element.
- `__equally_split` emits `num_threads + 1` boundary positions.
- `__equally_split_point` uses a two-branch formula for early vs. late chunks.

## Dependencies
- Relies on `_ThreadIndex` from broader parallel headers that include this file.
- No direct includes beyond its own guard.

## Integration points
- `par_loop.h` uses `__equally_split_point` for manual chunk assignment.
- `find.h`, `multiway_merge.h`, and `multiway_mergesort.h` use these helpers for exact partition boundaries or sample placement.

## Risks
- Division by zero is possible if a caller passes `__num_threads == 0`; this header assumes upstream validation.
- Empty ranges are allowed and can produce empty partitions, so callers must tolerate zero-length chunks.

## Test/build signals
- No local assertions or tests.
- Heavily exercised indirectly by equal-split `find`, exact-splitting merge, and equal-splitting loop backends.
