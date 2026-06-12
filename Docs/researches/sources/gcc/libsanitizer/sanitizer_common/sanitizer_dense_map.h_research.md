# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_dense_map.h

## Purpose
This header is a sanitizer-local fork of LLVM's `DenseMap`, tuned for runtime use. The key changes are mmap-backed storage, the absence of iterators, and a non-shrinking allocation strategy.

## Important APIs/Data Structures
`DenseMapBase` implements most behavior: `reserve`, `clear`, `find`, `find_as`, `lookup`, `insert`, `try_emplace`, `erase`, `operator[]`, `forEach`, `grow`, `LookupBucketFor`, and `getMemorySize`. The concrete `DenseMap` owns `Buckets`, `NumEntries`, `NumTombstones`, and `NumBuckets`, and allocates bucket storage with `MmapOrDie`.

## Control Flow
Lookups use quadratic probing over a power-of-two bucket array. Insertions first locate an existing key or the best insertion slot, then grow if the table would exceed a 3/4 load factor or if too few truly empty buckets remain after accounting for tombstones. Growing allocates a new mmap-backed bucket array, rehashes/moves entries with `moveFromOldBuckets`, and unmaps the old storage. Erasure destroys the value and leaves a tombstone sentinel in the key slot.

## Dependencies
The header depends on common sanitizer utilities, `sanitizer_dense_map_info.h`, internal type traits, placement new, and page-size helpers for rounding mmap allocations.

## Integration Points
This map is an internal container used anywhere the sanitizer runtime needs associative storage without pulling in the full STL. It relies on `DenseMapInfo<KeyT>` specializations for sentinel keys and hashing.

## Risks
The container reserves sentinel key values, never shrinks, and can degrade to worst-case quadratic behavior under adversarial collisions. Small maps also over-allocate because buffers are page-rounded and sometimes intentionally inflated to consume at least a meaningful fraction of a page.

## Test/Build Signals
This is template-only code, so successful instantiation for the selected key/value types is the immediate build signal. The explicit equality operators and `forEach` traversal support also indicate the main testing surface available to runtime unit tests.
