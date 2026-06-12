# Research: sources/linux/fs/ocfs2/quota_local.c

## Purpose
`quota_local.c` implements OCFS2's per-node local quota files. Local files store node-local quota deltas and allocated dquot slots so normal filesystem operations can journal quota changes locally, while global quota synchronization and recovery later fold those deltas into the cluster-wide quota files.

The file manages local quota file layout, bitmap chunks, local dquot allocation and release, quota format registration, quota file initialization/cleanup, and recovery of another node's unclean local quota file.

## Important APIs/Data Structures
- `ocfs2_quota_format`: `quota_format_type` for `QFMT_OCFS2`, backed by `ocfs2_format_ops`.
- `ocfs2_format_ops`: quota format callbacks for checking files, reading local/global info, writing global info, and freeing local info.
- `struct ocfs2_quota_chunk`: in-memory holder for one local quota chunk header buffer and chunk number.
- `struct ocfs2_recovery_chunk`: recovery copy of a chunk bitmap from an unclean local quota file.
- `struct ocfs2_quota_recovery`: per-quota-type lists of recovery chunks.
- Layout helpers such as `ol_quota_entries_per_block()`, `ol_chunk_blocks()`, `ol_quota_chunk_block()`, `ol_dqblk_block()`, and `ol_dqblk_off()` encode the local quota file block/chunk/entry format.
- Public local quota routines include `ocfs2_begin_quota_recovery()`, `ocfs2_finish_quota_recovery()`, `ocfs2_free_quota_recovery()`, `ocfs2_local_write_dquot()`, `ocfs2_create_local_dquot()`, and `ocfs2_local_release_dquot()`.

## Control Flow
Quota file validation starts in `ocfs2_local_check_quota_file()`, which reads and validates the local quota header magic/version, then reads and validates the corresponding global quota header.

Local quota activation uses `ocfs2_local_read_info()`. It allocates `struct ocfs2_mem_dqinfo`, reads global quota info, locks the local quota inode exclusive, reads local header state, records unclean local file data for recovery if `OLQF_CLEAN` is absent, loads chunk header buffers into memory, clears `OLQF_CLEAN`, and journals the updated local info block. Cleanup in `ocfs2_local_free_info()` verifies all chunk entries are free, releases chunk buffers, optionally marks the local file clean, unlocks the local quota inode, and frees private state.

Local dquot creation uses `ocfs2_create_local_dquot()`. It takes the local quota inode `ip_alloc_sem`, finds a free bitmap bit in existing chunks or extends the file, computes the local logical and physical dquot location, writes the initial local dquot delta record, and marks the chunk bitmap bit allocated. File extension either grows the last chunk by one entry block or adds a new chunk header plus data block.

Local dquot writes use `ocfs2_local_write_dquot()`, which reads the physical local quota block and journals an update through `olq_set_dquot()`. The local record stores the id plus `dqb_spacemod` and `dqb_inodemod`, computed from current dquot usage minus the original usage captured from global quota.

Recovery is split into begin and finish phases. `ocfs2_begin_quota_recovery()` runs after journal replay for a dead slot, locks each enabled local quota file in recovery mode, and snapshots occupied chunk bitmaps. `ocfs2_finish_quota_recovery()` later locks the file noqueue, checks whether it is still unclean, calls `ocfs2_recover_local_quota_file()`, and marks other-node files clean. Recovery iterates copied bitmap bits, reads local dquot deltas, gets the matching global dquot, locks the global quota file, applies the delta to current usage, releases the crashed node's global use count, clears the local bitmap bit, and journals all changes.

## Dependencies
This file depends on the generic quota core and OCFS2 quota-private definitions, global quota helpers from `quota_global.c`, OCFS2 journaling, metadata validation, system file lookup, inode cluster locks, allocation extension, and buffer-head I/O.

It relies on local quota system inodes `LOCAL_USER_QUOTA_SYSTEM_INODE` and `LOCAL_GROUP_QUOTA_SYSTEM_INODE`, and global quota system inodes for header validation. It uses slab caches `ocfs2_qf_chunk_cachep` and OCFS2 dquot-private state.

## Integration Points
- Registered as the OCFS2 quota format through `ocfs2_quota_format`.
- Called by the quota core when enabling/disabling quota files for a mounted filesystem.
- Called from global quota operations for local dquot creation, local writes, and local release.
- Called by OCFS2 recovery paths to collect and replay quota changes from a failed node slot.
- Uses global quota locking and qtree updates indirectly through `ocfs2_global_read_info()` and `ocfs2_global_release_dquot()`.

## Risks
- Local quota file layout math is dense; block/chunk/offset helpers must stay consistent with on-disk structures and blocksize reserved trailer space.
- Recovery correctness depends on copying chunk bitmaps before modifying files and on journal replay having already made local quota file metadata trustworthy.
- `ocfs2_local_free_info()` refuses to mark a file clean if entries remain allocated, which protects recovery but can leave future recovery work if shutdown was incomplete.
- Extension paths assume `dqio_sem` and `ip_alloc_sem` serialize changes; missing those locks could corrupt chunk lists and bitmaps.
- Recovery skips a local quota file if another node holds the noqueue lock, assuming that node is doing recovery.

## Test/Build Signals
- Compile-time signals include the `quota_format_ops` callback signatures and local quota structure layout references.
- Runtime signals include header magic/version checks, quota block ECC validation, bitmap/free-count consistency checks, and tracepoints such as `trace_ocfs2_recover_local_quota_file`, `trace_olq_set_dquot`, and `trace_ocfs2_finish_quota_recovery`.
- Functional scenarios should cover quota activation/deactivation, creating enough dquots to extend chunks, dirtying local dquots, clean unmount marking, simulated unclean local quota recovery, and concurrent recovery lock contention.
