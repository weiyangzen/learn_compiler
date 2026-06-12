# Research: sources/linux/drivers/md/dm-bio-prison-v2.c

## Purpose
`dm-bio-prison-v2.c` implements the second-generation DM bio prison. It tracks cells keyed by overlapping block ranges and supports shared bio-associated locks, exclusive locks with levels, quiesce continuations, promotion, and unlocking that returns detained bios.

## Important APIs/data structures
Exported APIs include `dm_bio_prison_create_v2()`, `dm_bio_prison_destroy_v2()`, `dm_bio_prison_alloc_cell_v2()`, `dm_bio_prison_free_cell_v2()`, `dm_cell_get_v2()`, `dm_cell_put_v2()`, `dm_cell_lock_v2()`, `dm_cell_quiesce_v2()`, `dm_cell_lock_promote_v2()`, `dm_cell_unlock_v2()`, `dm_bio_prison_init_v2()`, and `dm_bio_prison_exit_v2()`.

`struct dm_bio_prison_v2` contains a workqueue pointer, one spinlock, an RB root of cells, and a cell mempool. Public `struct dm_bio_prison_cell_v2` contains lock state, exclusive level, shared count, quiesce continuation, RB node, key, and detained bio list.

## Control flow
Creation initializes the prison lock, RB root, workqueue pointer, and slab-backed mempool. `__find_or_insert()` searches the RB tree by overlapping range key and either returns an existing cell or initializes/inserts the caller's preallocated cell.

`dm_cell_get_v2()` attempts a shared lock for a bio. If an existing exclusive lock has a level greater than or equal to the requested level, the bio is detained and the call returns false; otherwise shared count is incremented and the call returns true. `dm_cell_put_v2()` decrements shared count and either queues a pending quiesce continuation, erases an unlocked cell, or leaves the cell active.

`dm_cell_lock_v2()` establishes an exclusive lock without an associated bio. It fails with `-EBUSY` if another exclusive lock exists, otherwise returns whether shared users must quiesce. `dm_cell_quiesce_v2()` queues the continuation immediately if no shared users remain or stores it for the last `put`. `dm_cell_lock_promote_v2()` raises an exclusive lock level and reports whether quiescing is needed. `dm_cell_unlock_v2()` merges detained bios into the caller's list and either erases the cell or leaves it alive if shared locks remain.

## Dependencies
The file depends on `dm.h`, `dm-bio-prison-v2.h`, kernel spinlocks, mempools, slab caches, module exports, RB trees, workqueues, bios, and `rwsem.h` indirectly. It uses a single spinlock rather than the v1 per-region lock partitioning.

## Integration points
V2 is initialized and exited by the module hooks in `dm-bio-prison-v1.c`. DM targets that need level-aware shared/exclusive coordination use this API and supply a workqueue for quiesce continuations. Callers allocate cells through the prison mempool and free them when functions return ownership.

## Risks
The implementation contains FIXME comments about packing fields, unknown shared lock levels forcing all shared locks to quiesce, and possible starvation from shared locks granted above the exclusive level. A single prison-wide spinlock may be a scalability bottleneck. Callers must carefully interpret return values: some functions return ownership for freeing, some return quiesce-needed status, and shared lock denial detains the bio. Workqueue lifetime must outlive queued quiesce continuations.

## Test/build signals
Build signals include exported GPL symbols and successful v2 init from the combined bio-prison module. Runtime tests should cover shared get/put, exclusive lock conflicts, shared locks allowed above exclusive level, denied shared bios returned at unlock, quiesce continuation immediate and delayed queueing, promotion, and cell freeing ownership. Concurrency tests should stress overlapping and non-overlapping keys under the single lock.
