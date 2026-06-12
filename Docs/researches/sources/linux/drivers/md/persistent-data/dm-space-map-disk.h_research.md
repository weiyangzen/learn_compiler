# Research: sources/linux/drivers/md/persistent-data/dm-space-map-disk.h

## Purpose
This header declares construction APIs for disk-backed `dm_space_map` instances. It exists because construction is cyclic with the transaction manager.

## Important APIs/data structures
It forward-declares `struct dm_space_map` and `struct dm_transaction_manager`. The public constructors are `dm_sm_disk_create(struct dm_transaction_manager *tm, dm_block_t nr_blocks)` and `dm_sm_disk_open(struct dm_transaction_manager *tm, void *root, size_t len)`.

## Control flow
Callers either create a fresh space map for a known block count or open one from a serialized root. Both return a `dm_space_map` vtable instance or an encoded error pointer.

## Dependencies
The header includes `dm-block-manager.h` for `dm_block_t`. Implementation additionally depends on common space-map and transaction-manager code.

## Integration points
It plugs the disk variant into callers that operate only on the generic `dm_space_map` interface.

## Risks
Callers must pass the correct root buffer and length to open. Because construction participates in transaction-manager cycles, lifetime ordering must keep the transaction manager alive while the space map is in use.

## Test/build signals
Compile-time signals are prototype consistency with `dm-space-map-disk.c`. Runtime checks should verify error-pointer handling for allocation/open failures and successful root round-tripping.
