# Research: sources/linux/drivers/md/dm-snap-persistent.c

## Purpose
`dm-snap-persistent.c` implements the persistent snapshot exception store. It stores snapshot metadata on the COW device so snapshot state survives reboot, supports loading existing exceptions, allocating new COW chunks, committing exception metadata with flush/FUA ordering, reporting usage/status, invalidating snapshots, and preparing/committing snapshot merges.

## Important APIs/Data Structures
- On-disk structures are `struct disk_header` and `struct disk_exception`, both little-endian and packed. The header stores magic, validity, version, and chunk size; each exception maps `old_chunk` to `new_chunk`.
- `struct pstore` is the in-memory persistent store context. It tracks metadata buffers, current metadata area, next free COW chunk, committed exception index, pending commit count, callbacks, a `dm_io_client`, and a metadata workqueue.
- `SNAP_MAGIC`, `SNAPSHOT_DISK_VERSION`, `NUM_SNAPSHOT_HDR_CHUNKS`, and `DM_CHUNK_SIZE_DEFAULT_SECTORS` define the disk format and defaults.
- Store callbacks implement the `dm_exception_store_type` contract: constructor/destructor, `read_metadata`, `prepare_exception`, `commit_exception`, merge callbacks, `drop_snapshot`, `usage`, and `status`.
- Two names are registered: `"persistent"` and compatibility alias `"P"`.

## Control Flow
Construction allocates `struct pstore`, initializes validity/version/counters, creates the `ksnaphd` metadata workqueue, parses the optional overflow flag `O`, and installs the context into the generic exception store. Metadata loading starts with `read_header()`, which may choose a default chunk size, create a `dm_io_client`, allocate metadata buffers, and read chunk zero. A zero magic creates a new snapshot; otherwise the header must match the expected magic and disk version, and on-disk chunk size can override the supplied table chunk size.

For an existing valid snapshot, `read_exceptions()` uses `dm-bufio` with prefetch to read metadata areas. `insert_exceptions()` stops at the first exception whose `new_chunk` is zero, updates `next_free`, and calls back into `dm-snap.c` to populate the completed exception table. New snapshots write a header and zero the first metadata area.

When a new exception is needed, `persistent_prepare_exception()` checks COW space, assigns `e->new_chunk = next_free`, advances past metadata chunks with `skip_metadata()`, and increments `pending_count`. `persistent_commit_exception()` writes the exception into the in-memory area, queues its callback, optionally marks the snapshot invalid, zeroes the next metadata area when needed, writes the current metadata area with preflush/FUA/sync, advances areas, and finally invokes queued callbacks with the resulting validity.

Merge support walks backward through metadata with `persistent_prepare_merge()`, identifying consecutive old/new chunk ranges. `persistent_commit_merge()` clears the merged exceptions from the metadata area, writes it with ordering, decrements `current_committed`, and adjusts `next_free` for status reporting. `persistent_drop_snapshot()` clears the validity flag and writes the header.

## Dependencies
The store depends on `dm-exception-store.h` and uses `dm_snap_cow()`/snapshot context from the main snapshot target. It uses `dm_io` for chunk reads/writes, `dm-bufio` for metadata scanning and prefetch, vmalloc-backed buffers sized by snapshot chunk size, kernel workqueues to avoid recursive metadata submission, and block flush/FUA flags for persistence ordering.

## Integration Points
- Registered by snapshot module initialization through `dm_persistent_snapshot_init()`.
- Called by `dm-snap.c` through the generic exception-store vtable during snapshot construction, COW exception allocation, copy completion, merge, status, and invalidation.
- The optional userspace overflow support flag affects how `dm-snap.c` treats COW exhaustion.
- Metadata usage values feed snapshot `status` output.

## Risks
- Disk-format compatibility is intentionally strict; mismatched versions are rejected.
- Metadata area accounting must skip header/metadata chunks or data chunks can overlap metadata.
- Commit ordering relies on synchronous writes with `REQ_PREFLUSH | REQ_FUA | REQ_SYNC`; relaxing this can corrupt persistent snapshots after crashes.
- Callback batching depends on `pending_count` and assumes commit callbacks are not manipulated concurrently.
- If zeroing the next metadata area or writing current metadata fails, the snapshot is marked invalid and callbacks observe failure.
- Read-header error paths allocate `io_client` before `alloc_area()`; destructor must tolerate partially initialized state.

## Test/Build Signals
- Build requires `dm-io`, `dm-bufio`, and exception-store interfaces.
- New persistent snapshot creation should write a header and report `P` or `PO` plus chunk size in table status.
- Reloading a valid snapshot should rebuild exception tables from metadata.
- COW exhaustion should either invalidate or enter overflow behavior depending on the `O` option.
- Snapshot merge tests should show exceptions removed from metadata in reverse order and usage decreasing or stabilizing according to the documented `next_free` approximation.
