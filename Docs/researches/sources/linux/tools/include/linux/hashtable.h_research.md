# Research: sources/linux/tools/include/linux/hashtable.h

## Purpose
Provides statically sized hash table macros built on kernel hlist primitives.

## Important APIs/data structures
`DEFINE_HASHTABLE`, `DECLARE_HASHTABLE`, `HASH_SIZE`, `HASH_BITS`, `hash_min`, `hash_init`, `hash_add`, `hash_hashed`, `hash_empty`, `hash_del`, and iteration macros including safe and possible-bucket variants.

## Control flow
Tables are arrays of `struct hlist_head`. Keys are hashed with `hash_min` into a bucket, nodes are inserted at bucket heads, deletion delegates to hlist deletion, and iteration macros walk all buckets or a selected key bucket.

## Dependencies
Includes `linux/list.h`, `linux/types.h`, `linux/kernel.h`, `linux/bitops.h`, `linux/hash.h`, and `linux/log2.h`.

## Integration points
Used by tools code that ports kernel hash-table patterns without dynamic hash table metadata.

## Risks
`HASH_BITS` only works for arrays, not pointers. No locking is provided; callers must synchronize mutation and iteration.

## Test/build signals
Unit tests should cover init, add, lookup iteration, deletion, empty detection, and hash table declarations of different sizes.
