# Research: sources/linux/drivers/md/dm-vdo/physical-zone.c

## Purpose
`physical-zone.c` manages VDO physical zones: PBN lock lifecycle, lock pools, physical block allocation in a zone, retries across zones and clean-slab waits, provisional reference release, and debug dumping.

## Important APIs and Data Structures
- Public functions: `vdo_is_pbn_read_lock()`, `vdo_downgrade_pbn_write_lock()`, `vdo_claim_pbn_lock_increment()`, provisional-reference assign/unassign, `vdo_make_physical_zones()`, `vdo_free_physical_zones()`, `vdo_get_physical_zone_pbn_lock()`, `vdo_attempt_physical_zone_pbn_lock()`, `vdo_allocate_block_in_zone()`, `vdo_release_physical_zone_pbn_lock()`, and `vdo_dump_physical_zone()`.
- `LOCK_IMPLEMENTATIONS` maps lock type to display name and release reason.
- `struct pbn_lock_pool` owns a fixed pool of reusable `pbn_lock` instances overlaid with idle list nodes through `idle_pbn_lock`.
- `LOCK_POOL_CAPACITY` is twice the maximum user VIO count because each user data VIO may need read and write locks.

## Control Flow
- Zone initialization creates a PBN operation `int_map`, a fixed lock pool, assigns thread ID and allocator, links to the next physical zone, and creates the default thread.
- PBN lock acquisition borrows a lock first, attempts to insert it into the `pbn_operations` map, and returns either the existing lock or the new lock.
- Allocation calls `vdo_allocate_block()`, obtains a write lock on the new PBN, asserts the lock was not already held, increments holder count, and assigns a provisional reference.
- On `VDO_NO_SPACE`, `continue_allocating()` rotates to the next physical zone or waits for a clean slab, then relaunches the data VIO.
- Lock release decrements holder count; the last holder removes the map entry, releases any provisional reference via the allocator, zeroes the lock, and returns it to the pool.

## Dependencies
- VDO dependencies include block map, completion, constants, data VIO, dedupe, encodings, flush, int-map, slab depot, status codes, and owning `vdo`.
- Utility dependencies include memory allocation, assertions, and logger.
- Kernel dependencies include lists and atomics.

## Integration Points
- Data write allocation and dedupe paths use PBN locks to serialize physical block ownership and reference-count changes.
- Packer compressed writes can share/downgrade locks and use `fragment_locks`.
- Slab allocator integration provides actual block allocation and clean-slab wait queues.
- Logical zones rotate across physical zones using the `next` pointer set here.

## Risks
- Lock pool is fixed-size and does not grow; exhausting it is treated as a lock error and asserted as unexpected.
- `vdo_attempt_physical_zone_pbn_lock()` pre-borrows locks for the common case, so all error paths must return unused locks to avoid pool leaks.
- Reference-count increment claims are atomic and can exceed the limit; callers must release locks promptly when claims fail.
- Allocation retry flow dispatches completions to other zone threads; callers must not touch the data VIO after `vdo_allocate_block_in_zone()` returns false.

## Test/Build Signals
- Build requires allocator, data VIO, wait queue, and `int_map` support.
- Tests should cover lock create/get/contention, downgrade, increment claiming limits, provisional reference release, pool exhaustion handling, allocate success, no-space zone rotation, clean-slab wait retry, and release of shared holders.
