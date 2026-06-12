# Research: sources/linux/fs/xfs/xfs_dquot.c

## Purpose
Implements in-core XFS dquot allocation, lookup, disk read/allocation, limit/timer adjustment, cache lifetime, flushing, buffer attachment, locking, and slab cache setup.

## Important APIs/Data Structures
Exports `xfs_dqtrx_cache` and manages a private `xfs_dquot_cache`. Public functions include `xfs_qm_dqget`, `xfs_qm_dqget_inode`, `xfs_qm_dqget_next`, `xfs_qm_dqget_uncached`, `xfs_qm_dqrele`, `xfs_qm_dqflush`, `xfs_qm_init_dquot_blk`, `xfs_dquot_to_disk`, buffer attach/use/detach helpers, and dquot locking helpers. `struct xfs_dquot` state comes from `xfs_dquot.h`; cache lookup uses radix trees and `lockref`.

## Control Flow
Dquot lookup first validates quota type, probes the in-core radix tree, reads or allocates disk backing on miss, initializes from disk, and inserts with duplicate handling. Disk allocation maps quota inode space, initializes a dquot chunk, commits the transaction while retaining the buffer, and returns it locked. Flush attaches or reuses a buffer, validates incore limits/timers, writes disk fields and CRC/LSN, links the log item to the buffer iodone list, and queues writeback through AIL pushers. Release moves unused dquots to the LRU.

## Dependencies
Depends on quota inode mapping, bmap allocation, transaction reservations, buffer verifiers, AIL/log forcing, health tracking, radix trees, list_lru, lockref, mutex/completion/waitqueue primitives, and quota defaults.

## Integration Points
Quota accounting and inode attachment call dquot lookup APIs. Dquot log item code calls buffer attach/use and flush helpers. Buffer iodone calls `xfs_buf_dquot_iodone` to finish flush completion.

## Risks
Lock ordering spans inode locks, quota tree locks, dquot locks, flush completions, and LRU locks. Dqflush can run from reclaim, so attached buffers avoid allocation in that path. Incorrect timers or type/id checks can corrupt quota enforcement or mark metadata sick.

## Test/Build Signals
Runtime signals include quota on/off lookup errors, quotacheck initialization, LRU reclaim, dquot verifier/CRC failures, AIL push behavior, and slab init/exit success.
