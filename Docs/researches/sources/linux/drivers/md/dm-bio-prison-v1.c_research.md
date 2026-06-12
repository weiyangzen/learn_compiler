# Research: sources/linux/drivers/md/dm-bio-prison-v1.c

## Purpose
`dm-bio-prison-v1.c` implements the original device-mapper bio prison and deferred-set helper. A bio prison detains bios by block-range keys so conflicting work can serialize access to virtual or physical thin-provisioning regions. The deferred set delays work until outstanding entries in older epochs complete.

## Important APIs/data structures
Exported prison APIs include `dm_bio_prison_create()`, `dm_bio_prison_destroy()`, `dm_bio_prison_alloc_cell()`, `dm_bio_prison_free_cell()`, `dm_cell_key_has_valid_range()`, `dm_bio_detain()`, `dm_cell_release()`, `dm_cell_release_no_holder()`, `dm_cell_error()`, and `dm_cell_visit_release()`.

Exported deferred-set APIs include `dm_deferred_set_create()`, `dm_deferred_set_destroy()`, `dm_deferred_entry_inc()`, `dm_deferred_entry_dec()`, and `dm_deferred_set_add_work()`.

Internal structures are `struct prison_region`, `struct dm_bio_prison`, `struct dm_deferred_entry`, and `struct dm_deferred_set`. Public structures from the header include `struct dm_cell_key` and `struct dm_bio_prison_cell`.

## Control flow
`dm_bio_prison_create()` allocates a flexible prison with one region per DM hash lock, initializes spinlocks and RB roots, and creates a mempool of prison cells. `dm_bio_detain()` hashes the key to a region, locks it, and calls `__bio_detain()`. If an overlapping key already exists, the new bio is appended to that cell's bio list and the call returns held; otherwise the preallocated cell is initialized, inserted into the RB tree, and the caller becomes holder.

Release functions remove cells from the RB tree and optionally return the holder and detained bios. `dm_cell_error()` releases all bios and completes them with an error. `dm_cell_visit_release()` lets a caller inspect a cell under the region lock immediately before erasing it.

The deferred-set code maintains a circular array of 64 entries. Incrementing returns the current entry and raises its count. Decrementing lowers the count and sweeps completed entries, splicing deferred work onto the caller's list. Adding work either returns no-defer when the current sweeper entry is empty, or queues work on the current entry and advances the current index when the next entry is unused.

Module init/exit initializes the v1 cell slab cache and also calls the v2 init/exit functions through `_inits` and `_exits`, so this file owns the combined bio-prison module hooks.

## Dependencies
The file depends on `dm.h`, `dm-bio-prison-v1.h`, `dm-bio-prison-v2.h`, kernel spinlocks, mempools, slab caches, RB trees, bios, module hooks, and DM hash-lock helpers. It uses `dm_num_hash_locks()` and `dm_hash_locks_index()` for region partitioning.

## Integration points
DM thin provisioning and related targets can use the prison to serialize bios that overlap a key range. Callers manage preallocated cells through the mempool wrappers and must release/free cells when ownership returns. The deferred-set helper coordinates delayed work until earlier shared reads or operations complete. V1 and v2 share module lifecycle through this file.

## Risks
Key comparison treats overlapping ranges as equal, so callers must enforce `BIO_PRISON_MAX_RANGE` and boundary rules with `dm_cell_key_has_valid_range()`. A cell preallocation must be supplied for insertion paths and freed by the caller when unused or after release ownership returns. Lock partitioning assumes keys in a bounded range map to a single region; invalid ranges could cross locks and corrupt serialization. Deferred-set logic relies on callers decrementing every increment and providing initialized work lists. Module init must unwind v1/v2 slab caches in reverse order on failure.

## Test/build signals
Build signals include successful exports and linkage with v2 init/exit. Runtime tests should cover detaining first and subsequent overlapping bios, non-overlapping range insertion, release with and without holder, error completion, visit-and-release atomicity, invalid range warnings, and deferred-set add/inc/dec sweep behavior. Concurrency tests should target multiple hash regions and IRQ-safe lock paths.
