# Research: sources/linux/drivers/md/persistent-data/dm-bitset.c

## Purpose
This file implements a persistent bitset as a thin wrapper around `dm_array` of little-endian 64-bit words. It adds a one-word mutable cache to avoid repeated array lookups for nearby bit operations.

## Important APIs/data structures
`BITS_PER_ARRAY_ENTRY` is 64. `bitset_bvt` describes array values as `__le64` words without refcount callbacks. `packer_context` converts per-bit callbacks into packed words for `dm_bitset_new`. Public exports include initialization, create, resize, delete, flush, set, clear, test, and cursor functions.

## Control flow
Set/clear/test call `get_array_entry`, which flushes a dirty cached word if switching array entries, then loads the requested word. Mutating operations set bits in `current_bits` and mark the cache dirty; `dm_bitset_flush` writes the cached word back through `dm_array_set_value`. Cursor iteration reads packed words through an array cursor and advances bit-by-bit.

## Dependencies
It depends on `dm-bitset.h`, `dm-transaction-manager.h`, and indirectly on the array and btree layers.

## Integration points
The file provides a reusable bitmap-like persistent container for higher-level metadata. It exposes the same immutable-root style as arrays: operations may return a new root even for tests if cache flushing occurs.

## Risks
The bitset does not know the logical bit count except where provided to resize or cursor begin. Out-of-bounds bits in the final word are not inherently detected. Forgetting `dm_bitset_flush` can lose cached changes.

## Test/build signals
Tests should cover cache flush on word changes, set/clear/test root updates, resize default values, cursor skip across word boundaries, empty cursor behavior, and generated packed data from `dm_bitset_new`.
