# Research: sources/linux/fs/f2fs/checkpoint.c

## Purpose

This file implements F2FS checkpoint coordination, metadata folio IO, checkpoint pack validation/writing, orphan inode recovery, dirty inode tracking, checkpoint request merging, and traced lock wrappers. It is central to F2FS consistency because checkpoints define the recoverable filesystem state.

## Important APIs/Data Structures

- Lock wrappers: `f2fs_down_read_trace`, `f2fs_down_write_trace`, trylock variants, `f2fs_up_read_trace`, `f2fs_up_write_trace`, `f2fs_lock_op`, `f2fs_trylock_op`, and `f2fs_unlock_op`.
- Metadata folio APIs: `f2fs_grab_meta_folio`, `f2fs_get_meta_folio`, `f2fs_get_meta_folio_retry`, `f2fs_get_tmp_folio`, `f2fs_ra_meta_pages`, `f2fs_sync_meta_pages`, and `f2fs_meta_aops`.
- Validity helpers: `f2fs_is_valid_blkaddr` and `f2fs_is_valid_blkaddr_raw`.
- Inode tracking APIs: `f2fs_add_ino_entry`, `f2fs_remove_ino_entry`, orphan inode acquire/add/remove/release helpers, dirty-device helpers, and dirty inode update/sync functions.
- Checkpoint APIs: `f2fs_get_valid_checkpoint`, `f2fs_recover_orphan_inodes`, `f2fs_write_checkpoint`, `f2fs_issue_checkpoint`, checkpoint thread start/stop/flush/init, and checkpoint cache init/destroy.
- Key structures used from F2FS headers include `struct f2fs_sb_info`, `struct f2fs_checkpoint`, `struct cp_control`, `struct inode_management`, `struct ino_entry`, and `struct ckpt_req_control`.

## Control Flow

On mount, `f2fs_get_valid_checkpoint` reads and validates both checkpoint packs using CRC and version checks, selects the newest valid pack, copies checkpoint payload blocks, and rejects corrupt checkpoints. If the orphan flag is present, `f2fs_recover_orphan_inodes` reads orphan blocks and calls `recover_orphan_inode` to truncate/delete orphaned inodes.

Metadata reads use `__get_meta_folio` to grab a meta-cache folio, submit a metadata read if not uptodate, wait for completion, validate the folio still belongs to the meta mapping, and propagate IO errors. Metadata writeback is driven by `f2fs_write_meta_pages` and `f2fs_sync_meta_pages`, which scan dirty meta folios, wait for writeback, clear dirty state, submit writes, and flush merged metadata IO.

Checkpoint write starts in `f2fs_write_checkpoint`. It rejects read-only devices, handles disabled checkpoint cases, takes global checkpoint locking, skips no-op cases, freezes filesystem operations via `block_operations`, flushes merged writes, increments checkpoint version, flushes NAT/SIT state, saves in-memory current segments, and calls `do_checkpoint`. `do_checkpoint` updates checkpoint fields and flags, writes NAT bits, checkpoint payload, orphan blocks, data/node summaries, flushes metadata and device cache, commits the final checkpoint page with barrier semantics, invalidates borrowed meta-cache ranges, releases inode tracking entries, and advances the active checkpoint pack.

`f2fs_issue_checkpoint` optionally merges synchronous checkpoint requests through a dedicated kernel thread. Requests are appended to an llist, the thread runs one checkpoint, and all queued request completions receive the same result and latency accounting.

## Dependencies

The file depends on F2FS node, segment, recovery, IO-stat, and trace infrastructure; Linux folio/writeback APIs; block device statistics and cache flushes; radix trees; kthreads; wait queues; quota sync; and fault injection hooks.

## Integration Points

- Segment/NAT/SIT code supplies summary writing, NAT/SIT flushing, bitmaps, and prefree segment cleanup.
- Node and data writeback must quiesce during checkpoints through `cp_rwsem`, `cp_global_sem`, `node_change`, and `node_write`.
- Mount/recovery logic uses checkpoint validation and orphan recovery.
- Sysfs/debug/trace consumers use checkpoint latency, lock elapsed-time, IO statistics, and checkpoint request stats.
- Compression, encryption, and verity paths share meta mapping ranges that are invalidated after checkpoint.

## Risks

- Checkpoint ordering is safety-critical: dirty metadata, data writeback, cache flushes, final checkpoint page commit, and pack switching must remain ordered.
- Locking spans multiple semaphores and priority adjustments; wrong ordering can deadlock checkpoint, quota, GC, or writeback paths.
- Block validity checks set fsck-needed state and handle errors; false positives or missed invalid blocks affect recovery safety.
- Orphan inode accounting is limited by checkpoint pack capacity and fault injection can force ENOSPC.
- Request merging means one checkpoint result is shared by many callers; completion and thread shutdown races require careful barriers and flush logic.

## Test/Build Signals

- Build with F2FS, fault injection, IO stats, compression/encryption/verity combinations, and lock tracing tracepoints.
- Runtime validation should include mount after crash, orphan recovery, checkpoint pack CRC/version corruption, quota flush retries, checkpoint-disabled mode, merged checkpoint requests, metadata IO error injection, and fsck-needed flag propagation.
