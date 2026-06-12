# Research: sources/linux/drivers/md/md-cluster.h

## Purpose

`md-cluster.h` declares the clustered MD operation contract and public cluster helper entry points. It lets MD core and personalities call cluster coordination logic without depending on the concrete DLM implementation in `md-cluster.c`.

## Important APIs/Data Structures

- `struct md_cluster_operations` embeds `struct md_submodule_head` and exposes callbacks for joining/leaving a cluster, slot lookup, resync coordination, metadata update serialization, disk add/remove/re-add, bitmap loading/gathering/resizing/locking, and size updates.
- `md_setup_cluster(struct mddev *mddev, int nodes)` starts cluster setup for an array.
- `md_cluster_stop(struct mddev *mddev)` tears down cluster participation.
- `md_reload_sb(struct mddev *mddev, int raid_disk)` reloads superblock metadata after a peer update.

## Control Flow

The header is dispatch-only. MD setup code calls `md_setup_cluster()` when bitmap metadata indicates clustered operation. Once installed, the returned cluster backend is reached through `mddev->cluster_ops`. Array teardown calls `md_cluster_stop()`. Metadata and recovery paths call the appropriate operation-table functions as they enter or leave cluster-sensitive sections.

Common call sequences include `metadata_update_start()` before a local superblock change and `metadata_update_finish()` or `metadata_update_cancel()` afterward; `resync_start()`, repeated `resync_info_update()`, and `resync_finish()` around recovery; and `lock_all_bitmaps()`/`unlock_all_bitmaps()` around operations that require exclusive access to peer bitmap slots.

## Dependencies

The header includes `md.h` and forward-declares `struct mddev` and `struct md_rdev`. Implementations are expected to integrate with MD submodule registration through `struct md_submodule_head` and with MD rdev/device structures.

## Integration Points

- `md-bitmap.c` calls `md_setup_cluster()` while reading clustered bitmap superblocks and `md_cluster_stop()` during bitmap free/error paths.
- `md-cluster.c` defines the concrete callback table and public setup/stop/reload helpers.
- MD core and personalities use callbacks to coordinate metadata updates, recovery exclusion, disk membership changes, and capacity notifications.
- Bitmap backends and cluster callbacks meet through bitmap operations such as `load_bitmaps`, `gather_bitmaps`, `resize_bitmaps`, `lock_all_bitmaps`, and `unlock_all_bitmaps`.

## Risks

- The callback table is broad and partially stateful; callers must respect start/finish/cancel pairing for metadata and disk-add operations.
- Cluster hooks assume `mddev->cluster_info` and `mddev->bitmap_ops` are initialized consistently before use.
- Some callbacks return status where positive, zero, and negative values carry different meanings, especially bitmap locking and resync status.
- The header does not provide no-op inline fallbacks, so build configuration and call sites must ensure cluster support is present before dereferencing `mddev->cluster_ops`.

## Test/Build Signals

- Build validation should ensure all `struct md_cluster_operations` members are initialized by the cluster backend.
- Integration tests should exercise setup/stop, metadata start/finish/cancel, resync start/update/finish, disk add cancel, bitmap lock/unlock, and size update flows through the operation table rather than direct implementation calls.
