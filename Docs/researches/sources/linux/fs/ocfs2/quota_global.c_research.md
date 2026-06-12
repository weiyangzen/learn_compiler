# Research: sources/linux/fs/ocfs2/quota_global.c

## Purpose
`quota_global.c` implements OCFS2 operations over the cluster-wide quota files. It translates quota records between in-memory `struct dquot` state and the global on-disk qtree format, reads and writes global quota blocks without page cache involvement, synchronizes local per-node quota deltas into the global quota file, and wires OCFS2 into the generic VFS quota operation table.

The file is built around a strict locking model documented at the top of the source. Global quota modification requires the global quota inode cluster lock, inode `i_rwsem`, the inode allocation semaphore, and the quota info lock. Normal local quota writes, global sync, first dquot acquisition, last-reference release, and recovery all have distinct lock ordering requirements.

## Important APIs/Data Structures
- `ocfs2_global_ops`: `qtree_fmt_operations` used by generic quota qtree helpers. It provides disk-to-memory conversion, memory-to-disk conversion, and id matching for `struct ocfs2_global_disk_dqblk`.
- `ocfs2_quota_operations`: `dquot_operations` registered for OCFS2. It supplies acquire, release, dirty marking, quota-info writing, dquot allocation/destruction, and next-id iteration callbacks.
- `struct ocfs2_mem_dqinfo`: accessed via `sb_dqinfo(sb, type)->dqi_priv`; stores global quota inode, qtree metadata, lock resource, sync interval, delayed work, and cached global quota inode buffer state.
- `struct ocfs2_dquot`: OCFS2-private dquot data, including original usage counters, global use count, local quota offset, and delayed-drop list node.
- `ocfs2_quota_read()` and `ocfs2_quota_write()`: superblock quota I/O callbacks for global quotafile data. They map logical offsets through OCFS2 extents and read or journal physical quota blocks.
- `ocfs2_lock_global_qf()` / `ocfs2_unlock_global_qf()`: composite global quota file lock helpers.
- `__ocfs2_sync_dquot()`: central routine for merging local dquot changes into a global qtree record.

## Control Flow
Global quota setup begins in `ocfs2_global_read_info()`. It gets the user or group global quota system inode, locks it shared, maps the first block, locks quota info shared, reads the global info structure via `quota_read`, fills qtree parameters, initializes delayed work, and schedules periodic syncing.

Reads and writes bypass the page cache. `ocfs2_quota_read()` clips the request to inode size, translates logical quota blocks with `ocfs2_extent_map_get_blocks()`, validates quota block ECC through `ocfs2_read_quota_phys_block()`, and copies bytes out. `ocfs2_quota_write()` requires an already-started journal transaction, optionally extends inode size for preallocated quota space, reads or creates the target block, journals it as write/create, updates the buffer, bumps inode version, and marks the quota inode dirty.

`ocfs2_acquire_dquot()` takes `dq_lock`, locks the global quota file exclusive, reads any existing qtree dquot, increments global use count, preallocates qtree blocks if a new entry is needed, writes the qtree entry under quota-info lock, then creates the local dquot entry with `ocfs2_create_local_dquot()`. Successful acquisition sets `DQ_ACTIVE_B`.

`ocfs2_release_dquot()` handles the last dquot reference. If called from the downconvert thread, it queues delayed reference dropping to avoid cluster-lock deadlock. Otherwise it locks the global file, starts a transaction with delete credits, releases the global qtree entry through `ocfs2_global_release_dquot()`, releases the local file slot, clears `dq_off`, and clears active state.

Dirty dquots are normally persisted locally through `ocfs2_write_dquot()`. If administrator-set limits or times changed and no transaction is already active, `ocfs2_mark_dquot_dirty()` synchronizes immediately to the global quota file and then writes the local dquot. Periodic global sync is driven by `qsync_work_fn()`, which scans active dquots under a nonblocking `s_umount` read lock and calls `ocfs2_sync_dquot_helper()`.

## Dependencies
This file depends on the generic Linux quota and qtree APIs (`quota.h`, `quotaops.h`, `dqblk_qtree.h`), OCFS2 extent mapping, inode locking, journaling, metadata ECC, system files, DLM glue, and buffer-head I/O. It calls local quota routines declared in OCFS2 quota support, especially `ocfs2_local_write_dquot()`, `ocfs2_create_local_dquot()`, and `ocfs2_local_release_dquot()`.

It also relies on `dq_data_lock`, dquot internal locks, `dqio_sem`, and `qinfo_lock` semantics from the quota core. Memory allocation around quota I/O uses `memalloc_nofs_save()` to avoid filesystem recursion.

## Integration Points
- Registered as OCFS2's `dquot_operations` through `ocfs2_quota_operations`.
- Provides `ocfs2_global_ops` to qtree helpers for global quota file format handling.
- Called by local quota initialization and recovery when global quota state must be read, written, or synchronized.
- Uses OCFS2 system inodes `USER_QUOTA_SYSTEM_INODE` and `GROUP_QUOTA_SYSTEM_INODE`.
- Schedules delayed work per quota type to periodically fold local per-node quota changes into global state.

## Risks
- Lock ordering is fragile. The source explicitly documents orderings to avoid deadlocks across quota locks, inode cluster locks, transactions, and allocation semaphores.
- `ocfs2_quota_write()` assumes a current transaction with sufficient credits; missing transactions return `-EIO`, and insufficient credits would be a journaling correctness issue.
- Dquot release from the downconvert thread is deferred because taking quota locks there can deadlock cluster lock progress.
- Global qtree records include `dq_use_count`; mismatch between acquire, release, and recovery can leak or prematurely free global quota records.
- Periodic sync intentionally skips work if `s_umount` trylock fails, so recent local quota deltas can remain local until the next sync.

## Test/Build Signals
- Compile-time coverage should verify `const struct qtree_fmt_operations ocfs2_global_ops` and `const struct dquot_operations ocfs2_quota_operations` match kernel API signatures.
- Runtime validation signals include quota block ECC checks in `ocfs2_validate_quota_block()`, short-read/write error logging, and tracepoints such as `trace_ocfs2_sync_dquot`, `trace_ocfs2_acquire_dquot`, and `trace_ocfs2_release_dquot`.
- Useful functional scenarios are quota enable, first use of a uid/gid quota, repeated local dirtying followed by delayed sync, administrator limit updates, dquot release/free, global quota id iteration, and unmount cancellation of sync work.
