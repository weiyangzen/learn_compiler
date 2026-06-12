# Research: sources/linux/drivers/md/persistent-data/dm-array.h

## Purpose
This header declares the persistent array API. It documents the design: arrays are immutable between transactions, updates return new roots, and callers must store the logical array length separately.

## Important APIs/data structures
`struct dm_array_info` binds an array value type and transaction manager to a btree. `value_fn` supplies initial values for `dm_array_new`. `struct dm_array_cursor` combines a btree cursor with the currently loaded packed array block. The public API covers initialization, empty creation, resize, bulk creation, deletion, lookup, set, walk, and cursor iteration.

## Control flow
Callers initialize `dm_array_info`, create or load a root, then pass the root into read/update operations. Mutating calls return `new_root`; old roots remain valid if the caller holds references. Cursor flow is begin, get current value, next/skip, and end.

## Dependencies
The header depends on `dm-btree.h`, reusing `dm_btree_value_type` and the disk-endian annotations.

## Integration points
It is consumed directly by `dm-array.c` and by `dm-bitset.h/c`. It fits the broader persistent-data library by relying on `dm_transaction_manager` through `dm_array_info`.

## Risks
The API trusts caller-maintained sizes. Values must be supplied in on-disk format for write operations. The cursor exposes value pointers that are valid only while positioned on the current entry.

## Test/build signals
Header users should compile with sparse/endian annotations cleanly. Functional tests should verify immutable-root behavior, callback refcounts, cursor correctness, and `-ENODATA` on out-of-range access.
