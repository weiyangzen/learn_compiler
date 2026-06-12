# Research: sources/linux/drivers/md/persistent-data/dm-transaction-manager.h

## Purpose
This header declares the transaction manager API. It is the persistent-data layer that enforces immutable metadata updates and scopes block allocation/refcount changes to a transaction.

## Important APIs/data structures
`struct dm_transaction_manager` and `struct dm_space_map` are opaque. APIs include destroy, non-blocking clone creation, pre-commit/commit, new block, shadow block, read lock/unlock, direct refcount inc/dec and ranges, run coalescing via `dm_tm_run_fn`, ref lookup, shared-block test, block-manager access, prefetch issue, and create/open with a metadata space map.

## Control flow
Clients mutate metadata only through `dm_tm_new_block` and `dm_tm_shadow_block`. Commit is explicitly two-phase: flush all non-superblock changes with `dm_tm_pre_commit`, then update a write-locked superblock and call `dm_tm_commit`.

## Dependencies
The header depends on `dm-block-manager.h` for block types and manager access.

## Integration points
All persistent containers use this API rather than using the block manager directly. Metadata space-map creation/open is exposed here to resolve the construction cycle between the transaction manager and the space map.

## Risks
Callers must not unlock or partially update superblocks during the commit window. Non-blocking clones cannot safely call void operations that may block. Shadowing implicitly drops a reference on the original block.

## Test/build signals
Build should match exports in `dm-transaction-manager.c`. Tests should verify two-phase commit ordering, clone behavior, shadow semantics, refcount run coalescing, and error handling for read-only/blocking cases.
