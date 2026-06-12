# Research: sources/linux/drivers/md/persistent-data/dm-array.c

## Purpose
This file implements a persistent packed array abstraction on top of a btree. It stores array-block pointers in the btree and packs many fixed-size values into each array block for better metadata density than a key-per-value btree.

## Important APIs/data structures
The private `array_block` header stores checksum, capacity, entry count, value size, and block number. Public exports include `dm_array_info_init`, `dm_array_empty`, `dm_array_resize`, `dm_array_new`, `dm_array_del`, `dm_array_get_value`, `dm_array_set_value`, `dm_array_walk`, and cursor functions. The implementation uses `dm_btree_value_type` callbacks to maintain reference counts for stored values.

## Control flow
Creation starts with an empty btree. Resize either grows by extending or adding tail array blocks, or shrinks by trimming/deleting blocks. Lookups compute `index / max_entries` to find the array block and `index % max_entries` within it. Updates shadow the array block, adjust old/new value refs, and return a new root.

## Dependencies
It depends on `dm-btree.h`, `dm-space-map.h`, and `dm-transaction-manager.h`, plus the block validator API for checksums.

## Integration points
`dm-bitset.c` wraps this array as 64-bit words. Other metadata users can store block references by using the built-in block value type.

## Risks
Array size is not stored in the root, so callers must track size correctly. Value callbacks must match value ownership. Bounds errors return `-ENODATA`, but wrong caller-provided sizes can still produce logical mistakes.

## Test/build signals
Build should export all `dm_array_*` symbols. Tests should cover grow, shrink, get/set bounds, value refcount callbacks, checksum validation, walking, and cursor traversal.
