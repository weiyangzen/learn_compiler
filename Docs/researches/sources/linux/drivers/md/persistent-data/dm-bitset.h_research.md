# Research: sources/linux/drivers/md/persistent-data/dm-bitset.h

## Purpose
This header declares a persistent disk bitset API backed by `dm_array`. It emphasizes that callers must track the bitset length separately and flush cached updates before relying on a root.

## Important APIs/data structures
`struct dm_disk_bitset` embeds `dm_array_info` plus a cached word index, cached bits, and dirty/valid flags. `bit_value_fn` supplies generated bit values. `struct dm_bitset_cursor` tracks array cursor state, remaining entries, current word, and bit index.

## Control flow
Callers initialize one `dm_disk_bitset` per bitset instance, create or open a root, resize as needed, set/clear/test bits, flush pending cache state, and delete when done. Cursor flow requires a flushed root, then begin, next/skip, get value, and end.

## Dependencies
The header depends on `dm-array.h`, and through it on btree and transaction manager types.

## Integration points
This API is a convenience layer for metadata components that need compact persistent boolean state while still participating in transaction-manager immutability.

## Risks
Reads can trigger writes by flushing a dirty cache, so callers must handle `new_root` from `dm_bitset_test_bit`. The final word can contain unused bits, and this header explicitly warns that those out-of-range bits are not detected.

## Test/build signals
Compilation should validate exported prototypes against `dm-bitset.c`. Runtime tests should check cache dirtiness, root changes, bounds behavior inherited from arrays, and cursor correctness for non-multiple-of-64 lengths.
