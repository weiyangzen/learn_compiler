# Research: sources/linux/drivers/md/dm-thin-metadata.c

## Purpose

This file implements the persistent metadata engine for Device Mapper thin provisioning. It owns the on-disk thin-pool superblock, thin-device details, two-level mapping btree, metadata and data space maps, transaction commit/abort semantics, metadata snapshots for userspace, and query/update helpers used by the `thin-pool` and `thin` targets.

## Important APIs/Data Structures

- `struct thin_disk_superblock` is the packed on-disk root record. It stores checksum, flags, version, transaction id, held metadata snapshot root, data and metadata space-map roots, data mapping root, device-details root, block sizes, metadata block count, and feature flags.
- `struct disk_device_details` is the on-disk per-thin-device record: mapped block count, creation transaction id, creation time, and last snapshot time.
- `struct dm_pool_metadata` is the in-core pool metadata handle. It contains the block manager, transaction managers, data/metadata space maps, btree descriptors, root lock, roots, transaction id, metadata reserve, opened thin-device list, pre-commit callback, and fail/in-service flags.
- `struct dm_thin_device` is the in-core handle for one thin device. It tracks id, open count, changed/aborted flags, mapped block count, creation transaction, creation time, and snapshot time.
- Public entry points include `dm_pool_metadata_open/close`, thin creation/deletion/snapshot APIs, `dm_pool_open_thin_device`, mapping lookup/insert/remove APIs, space accounting APIs, commit/abort APIs, resize APIs, metadata snapshot APIs, `needs_check` handling, and callback registration.

## Control Flow

- Opening metadata allocates `dm_pool_metadata`, creates a block manager, checks whether the superblock is all zeroes, then either formats a new pool or opens an existing one. Formatting creates transaction managers, space maps, empty mapping/detail btrees, writes the initial superblock, and starts the first transaction.
- Superblock I/O is guarded by a validator that checks block number, magic, and checksum. `__begin_transaction()` rereads the superblock roots and transaction fields into `dm_pool_metadata`; `__commit_transaction()` writes changed device details, commits the data space map, pre-commits the metadata transaction, saves space-map roots, and updates the superblock.
- Thin creation creates an empty lower-level mapping btree and inserts it into the top-level device tree. Snapshot creation increments the origin mapping root, inserts a new device key pointing at the same root, advances pool time, and updates origin/snapshot detail records so sharing can be detected later.
- Mapping lookups use the two-level btree keyed by `(thin id, thin block)`. Stored values pack data-block number with creation time; unpacking compares the stored time with the device `snapshotted_time` to report whether the block may be shared.
- Insertion updates or inserts a packed mapping and increments `mapped_blocks` on first insert. Range removal temporarily removes the lower-level tree from the top-level tree, removes mapped leaves in runs, adjusts mapped count, and reinserts the updated root.
- Metadata snapshots commit current metadata, shadow-copy the superblock, clear unpublished space-map roots in the copy, hold references to mapping/detail roots, and publish the copy block through `held_root`. Release removes those held references and clears `held_root`.
- Abort destroys and recreates transaction/space-map state from the last committed superblock. If rollback fails, `fail_io` is set so all future metadata operations except close fail with `-EINVAL`.

## Dependencies

- Persistent-data infrastructure: `dm-block-manager`, `dm-transaction-manager`, `dm-btree`, disk and metadata space maps, and block validators.
- Device Mapper and Linux kernel primitives: `struct block_device`, `dm_block_t`, `rw_semaphore`, list handling, endian helpers, checksum helpers, and DM logging macros.
- The companion public contract in `dm-thin-metadata.h`, especially the opaque `dm_pool_metadata` and `dm_thin_device` handles consumed by `dm-thin.c`.

## Integration Points

- `dm-thin.c` calls this file to create/delete/snapshot thin devices, open device handles for active `thin` targets, allocate data blocks, insert mappings after zero/copy completion, remove mappings for discard, commit periodically, and switch metadata read-only/read-write with pool mode changes.
- The pre-commit callback lets the thin target run pool-specific work before metadata durability is advanced.
- Metadata threshold callbacks are registered on the metadata space map so the pool target can emit low-space events before metadata exhaustion.
- Userspace metadata snapshots expose a held root for tools that need a read-only consistent view of pool metadata.

## Risks

- Commit and abort ordering is critical: roots, space-map references, and changed device details must stay consistent or later recovery may see dangling btree roots or leaked blocks.
- `fail_io` is a hard degradation state. Callers must propagate failures and avoid assuming metadata can be repaired in-place after abort rollback fails.
- Snapshot sharing is time-based; incorrect updates to `time` or `snapshotted_time` could make writes skip required copy-on-write.
- The code allows delete while a thin device is open, but open-count and list handling must remain correct to avoid use-after-free or persistent detail leaks.
- Metadata shrink is rejected by `__resize_space_map()`, and callers must not treat resize as a general bidirectional operation.
- There is an explicit TODO that delete failure should mark the transaction invalid, indicating a known transactional integrity risk around partial delete failures.

## Test/Build Signals

- Build signal: this file must compile with persistent-data btree, block-manager, transaction-manager, and space-map symbols, and the function prototypes must match `dm-thin-metadata.h`.
- Format/open signal: zeroed metadata devices should format only when requested; existing devices must validate checksum, magic, feature flags, and unchanged data block size.
- Functional signal: create thin, create snapshot, open/close thin, map insert, mapped-range lookup, discard removal, commit, abort, metadata snapshot reserve/release, and data/metadata resize should all preserve status counters.
- Failure signal: injected btree, space-map, or commit errors should return negative errno, set `needs_check` through the caller path when appropriate, and prevent further metadata mutation when `fail_io` is reached.
