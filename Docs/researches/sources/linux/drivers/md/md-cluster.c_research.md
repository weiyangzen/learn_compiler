# Research: sources/linux/drivers/md/md-cluster.c

## Purpose

`md-cluster.c` implements clustered MD coordination using DLM lockspaces and lock value blocks. It lets multiple nodes assemble the same MD array with coordinated metadata updates, bitmap ownership, resync exclusion, disk add/remove notifications, and capacity changes. The module registers MD cluster operations as submodule `ID_CLUSTER`.

## Important APIs/Data Structures

- `struct dlm_lock_resource` wraps a DLM lockspace, lock status block, lock name, flags, wait queue, blocking AST callback, associated `mddev`, and current lock mode.
- `struct md_cluster_info` stores per-array cluster state: lockspace, local slot, receive/recovery threads, bitmap/resync/message/token/ack/no-new-dev lock resources, suspend range, recovery map, and state flags.
- `struct resync_info` is stored in bitmap lock LVBs to publish active resync ranges.
- `enum msg_type` defines the cluster message protocol: metadata update, resyncing range, new disk, remove, re-add, bitmap needs sync, capacity change, bitmap resize, and resync start.
- `struct cluster_msg` is the fixed LVB message payload with type, sender slot, range, device UUID, and raid slot.
- `cluster_ops` implements `struct md_cluster_operations` with join/leave, metadata, resync, disk, bitmap, and size callbacks.

## Control Flow

`join()` allocates `md_cluster_info`, creates a DLM lockspace using the MD UUID and cluster name, waits for a slot assignment through DLM recovery callbacks, creates the receive thread and named lock resources, establishes the token/ack/no-new-dev initial modes, and locks the local `bitmapNNNN` resource in protected-write mode. `load_bitmaps()` then gathers peer bitmap and resync state and marks the node as fully in-cluster.

Communication is serialized by `lock_comm()`, `lock_token()`, `__sendmsg()`, and `unlock_comm()`. A sender takes token/message locks, writes a `cluster_msg` into the message LVB, converts lock modes to trigger peer BASTs, waits for acknowledgement via the ack lock, and restores lock modes. The `recv_daemon()` reads the message LVB under the receive mutex and dispatches it through `process_recvd_msg()`.

Metadata updates use `metadata_update_start()` to hold the communication token while local metadata changes are made. `metadata_update_finish()` sends `METADATA_UPDATED`, selecting a good rdev descriptor so peers can reload a valid superblock. `metadata_update_cancel()` releases the same state on failure.

Resync coordination uses `resync_start()` to acquire the global `resync` DLM lock, `resync_info_update()` to publish active ranges in the bitmap LVB and broadcast `RESYNCING`, `area_resyncing()` to report suspended remote ranges, and `resync_finish()` to clear remote state and release the lock. Peer `RESYNCING` messages call `process_suspend_info()`, which may synchronize local bitmap state with remote progress and quiesce personality I/O around suspend range updates.

Node failure recovery is driven by DLM lockspace callbacks. `recover_slot()` marks a failed slot in `recovery_map`; `recover_bitmaps()` locks that slot's bitmap, copies its dirty bits into the local bitmap through `bitmap_ops->copy_from_slot()`, clears suspend info, and wakes recovery if needed.

Disk and size operations broadcast `NEWDISK`, `REMOVE`, `RE_ADD`, `BITMAP_RESIZE`, `METADATA_UPDATED`, and `CHANGE_CAPACITY` messages. `add_new_disk()` uses `no-new-dev` locking and uevents to ensure all nodes can see a device before metadata is committed. `resize_bitmaps()` and `update_size()` coordinate peer bitmap capacity and array capacity changes before notifying block devices.

## Dependencies

The file depends on Linux DLM (`linux/dlm.h`), kthreads, completions, wait queues, MD superblock definitions, `md.h`, `md-bitmap.h`, and `md-cluster.h`. It assumes MD personalities provide `quiesce`, `resize`, size, and recovery-thread behavior. Bitmap integration depends on the active bitmap backend implementing clustered slot operations and stats.

## Integration Points

- `md_setup_cluster()`/`md_cluster_stop()` are declared in the header and connect MD assembly/teardown to `cluster_ops`.
- Bitmap slot locks `bitmapNNNN` coordinate with `md-bitmap.c` slot loading/copying and with LVB resync range publication.
- MD metadata update paths call cluster hooks around `md_update_sb()` so all nodes reload metadata in order.
- Recovery paths consult `area_resyncing()`, `resync_status_get()`, `resync_info_get()`, and resync lock callbacks to avoid overlapping remote resync.
- Device management uses kobject uevents (`EVENT=ADD_DEVICE`, `DEVICE_UUID`, `RAID_DISK`) and `new_disk_ack()` to coordinate userspace-assisted discovery.
- Capacity changes integrate with `set_capacity_and_notify()` after peer bitmap `sync_size` consistency is verified.

## Risks

- Lock ordering is complex: token, message, ack, no-new-dev, bitmap, and resync locks interact with `reconfig_mutex`, receive mutex, and MD recovery threads.
- Interruptible DLM locking can leave requests queued; cancellation paths must correctly reset completion state.
- Message protocol compatibility depends on appending new `msg_type` values and keeping `cluster_msg` interpretation stable.
- Peer bitmap copying must avoid clearing active slots incorrectly; DLM `NOQUEUE` outcomes are used to infer whether a slot is occupied.
- Uevent-based new disk discovery can timeout or partially succeed across nodes, requiring careful cancellation to release the communication token.
- Cluster size changes rely on all peer bitmap `sync_size` values converging; failure handling must revert local size cleanly.

## Test/Build Signals

- Module init prints limited clustered RAID support and registers MD cluster functions.
- Build requires DLM and MD cluster support; tests should include join/leave, slot assignment, peer node failure, metadata update broadcast, resync range broadcast, disk add timeout/ack, remove/re-add, bitmap resize, and capacity update rollback.
- Runtime warnings include lock timeout messages, unknown received message types, self-message detection, and bitmap gather/copy failures.
