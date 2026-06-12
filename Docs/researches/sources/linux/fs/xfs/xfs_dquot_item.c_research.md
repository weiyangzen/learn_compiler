# Research: sources/linux/fs/xfs/xfs_dquot_item.c

## Purpose
Implements the XFS dquot log item, allowing dirty quota records to be logged, pinned, pushed from the AIL, flushed, and released through the generic transaction item framework.

## Important APIs/Data Structures
`struct xfs_dq_logitem` is accessed through `DQUOT_ITEM` and initialized by `xfs_qm_dquot_logitem_init`. The local `xfs_dquot_item_ops` table implements size, precommit, format, pin, unpin, release, committing, and push callbacks. Log formatting emits one `xfs_dq_logformat` vector and one `xfs_disk_dquot` vector.

## Control Flow
Formatting copies the incore dquot to disk format and records the disk block and buffer offset. Pin/unpin update `q_pincount` and wake waiters. `xfs_qm_dqunpin_wait` forces the log and waits for unpin. AIL push tries to lock the dquot and flush lock, obtains the attached buffer, runs `xfs_qm_dqflush`, queues the buffer for delayed write, and relocks the AIL. Precommit optionally verifies the dquot and attaches a buffer so later flush can avoid allocation.

## Dependencies
Depends on dquot core code, transaction/log item APIs, AIL locking, delayed-write buffer queues, log forcing, quota verification, and XFS error reporting.

## Integration Points
`xfs_dquot.c` embeds and initializes this item in every dquot. Transaction commit calls these callbacks when quota accounting dirties a dquot. Recovery consumes the log format in `xfs_dquot_item_recover.c`.

## Risks
AIL push lock ordering is sensitive because it drops and reacquires `ail_lock`. Dquot flush lock handling must complete on both success and error. The attached buffer must remain valid until the dirty dquot is flushed or detached.

## Test/Build Signals
Signals include successful quota transaction logging, no stuck dquot pin waits, AIL push progress, debug precommit verifier behavior, and correct delayed-write queueing of quota buffers.
