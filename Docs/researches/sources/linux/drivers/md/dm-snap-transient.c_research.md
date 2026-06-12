# Research: sources/linux/drivers/md/dm-snap-transient.c

## Purpose
`dm-snap-transient.c` implements the non-persistent snapshot exception store. It allocates COW chunks linearly from the snapshot device for the lifetime of the mapped device, but it stores no metadata and cannot reconstruct snapshot state after reload or reboot.

## Important APIs/Data Structures
- `struct transient_c` contains only `next_free`, the next free sector in the COW device.
- Store callbacks implement the generic `dm_exception_store_type` interface: constructor/destructor, metadata read, exception prepare/commit, usage, and status.
- Two store names are registered: `"transient"` and compatibility alias `"N"`.

## Control Flow
Construction allocates `struct transient_c`, initializes `next_free` to zero, and assigns it to `store->context`. `transient_read_metadata()` returns success without loading anything because transient snapshots have no persisted exceptions. For each new exception, `transient_prepare_exception()` checks that `next_free + chunk_size` fits in the COW device, sets `e->new_chunk` from the current free sector, and advances `next_free` by `store->chunk_size`. `transient_commit_exception()` immediately calls the supplied callback with the passed validity flag.

Usage reports total COW sectors, allocated sectors from `next_free`, and zero metadata sectors. Table status emits `N <chunk_size>`. Module init/exit register and unregister both store type names.

## Dependencies
The file depends on `dm-exception-store.h`, `dm_snap_cow()` from the snapshot target, block-device size helpers, and kernel allocation/export headers. Although it includes `dm-io`, it does not perform actual metadata I/O.

## Integration Points
- Used by `dm-snap.c` through the exception-store vtable for non-persistent snapshots.
- COW allocation feeds snapshot copy-on-write paths by assigning `dm_exception.new_chunk`.
- Status output is included in snapshot table output.
- Registered by snapshot exception-store initialization and removed during exit.

## Risks
- The store returns `-1` rather than a specific errno on COW exhaustion; callers treat any nonzero prepare result as failure.
- There is no persisted metadata, so reload/reboot loses exception mappings by design.
- Allocation is strictly linear and never reclaims chunks during the lifetime of a transient snapshot.
- Correctness depends on the generic snapshot layer serializing calls where needed; this store itself has no locks.

## Test/Build Signals
- Build validates compatibility with the exception-store vtable.
- A transient snapshot table should report `N <chunk_size>` and usage with zero metadata sectors.
- Reloading a transient snapshot should not recover previous exceptions.
- COW exhaustion should propagate through the snapshot target as overflow or invalidation depending on snapshot configuration.
