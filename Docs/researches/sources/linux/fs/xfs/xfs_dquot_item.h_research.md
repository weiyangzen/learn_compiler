# Research: sources/linux/fs/xfs/xfs_dquot_item.h

## Purpose
Declares the in-core dquot log item structure and its initializer.

## Important APIs/Data Structures
`struct xfs_dq_logitem` embeds `struct xfs_log_item`, points back to the owning `struct xfs_dquot`, records `qli_flush_lsn`, and uses `qli_lock` to protect the generic log item's attached buffer pointer and the `qli_dirty` flag. The only declared function is `xfs_qm_dquot_logitem_init`.

## Control Flow
The header has no executable flow. The lifecycle is defined by the implementation: initialize with a dquot, log through transactions, push from the AIL, flush to disk, and release through buffer iodone.

## Dependencies
Forward-declares dquot, transaction, and mount structures. Requires spinlock, LSN, and generic log item definitions from included XFS headers in consumers.

## Integration Points
Embedded in `struct xfs_dquot` from `xfs_dquot.h`. Used by `xfs_dquot.c` for buffer attachment and flush completion, and by `xfs_dquot_item.c` for transaction callbacks.

## Risks
The lock protects shared state accessed from transaction, AIL, and I/O completion contexts; bypassing it can race buffer attachment or dirty tracking. `qli_flush_lsn` is used to decide if AIL removal is safe after writeback.

## Test/Build Signals
Build failures catch missing initializer or structure-field users. Runtime coverage is quota logging and flush completion under concurrent dirtying.
