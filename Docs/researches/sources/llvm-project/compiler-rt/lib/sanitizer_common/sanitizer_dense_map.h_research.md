# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_dense_map.h

## Purpose
This header provides a sanitizer-local fork of LLVM's `DenseMap`, modified to allocate buckets with mmap, omit iterators, and never shrink.

## Important APIs/data structures
`DenseMapBase` implements common operations: `reserve`, `clear`, `contains`, `find`, `find_as`, `lookup`, `insert`, `try_emplace`, `insert_as`, `erase`, `operator[]`, `forEach`, equality comparison, and memory-size reporting. `DenseMap` owns the bucket pointer and entry/tombstone/bucket counts. Bucket storage defaults to `detail::DenseMapPair<KeyT, ValueT>`.

## Control flow
Lookups use open addressing with quadratic probing, stopping on an empty key and remembering tombstones for insertion. Insertions grow when load reaches 3/4 or when empty buckets fall below 1/8 because of tombstones. Growth allocates a new mmap-backed bucket array, initializes empty keys, moves live entries, destroys old bucket keys/values, and unmaps old storage. Clear and destruction handle trivially destructible values through faster paths.

## Dependencies
It depends on `sanitizer_common.h`, `sanitizer_dense_map_info.h`, `sanitizer_internal_defs.h`, `sanitizer_type_traits.h`, mmap helpers `MmapOrDie`/`UnmapOrDie`, page-size helpers, and sanitizer move/forward utilities.

## Integration points
Sanitizer runtime components can use this map without depending on LLVM ADT or malloc-backed containers. Custom key types integrate through `DenseMapInfo`.

## Risks
Keys must never equal the empty or tombstone sentinel values. The map is not thread-safe. `allocateBuckets` may expand small maps to consume an entire page. Assignment and copy rebuild storage and can be expensive. No iterators means callers must use `forEach`.

## Test/build signals
Signals include unit tests for insertion, lookup, deletion, tombstone reuse, growth, move/copy construction, custom key info, equality, and non-trivially destructible values.
