# Research: sources/linux/fs/xfs/xfs_trans_buf.c

## Purpose
This file implements transaction-aware buffer handling for XFS metadata. It attaches locked buffers to transactions, reads and verifies buffers in transaction context, tracks dirty byte ranges and special recovery types, handles buffer invalidation, and controls when joined buffers are released, held, ordered, or detached.

## Important APIs/data structures
Main APIs include `xfs_trans_get_buf_map`, `xfs_trans_read_buf_map`, `xfs_trans_bjoin`, `xfs_trans_brelse`, `xfs_trans_bdetach`, `xfs_trans_dirty_buf`, `xfs_trans_log_buf`, `xfs_trans_binval`, `xfs_trans_ordered_buf`, `xfs_trans_buf_set_type`, `xfs_trans_inode_buf`, and `xfs_trans_dquot_buf`. The important data structures are `struct xfs_trans`, `struct xfs_buf`, and `struct xfs_buf_log_item`, including flags such as `XFS_BLI_DIRTY`, `XFS_BLI_STALE`, `XFS_BLI_HOLD`, `XFS_BLI_ORDERED`, and log format flags such as `XFS_BLF_CANCEL`.

## Control flow
Lookups first search the transaction item list for an already-joined buffer matching target and map. Recursive gets increment `bli_recur`; new gets or reads call the buffer cache, initialize a buffer log item, add it to the transaction, and set `b_transp`. Logging marks the transaction dirty and records dirty byte ranges. Release drops recursive references first and only detaches clean, non-stale, non-held buffers. Invalidation marks the buffer stale, cancels logged ranges, sets recovery cancel state, and leaves cleanup to commit/unpin logic.

## Dependencies
The code depends on the XFS buffer cache, buffer log item implementation, metadata verifier ops, transaction item lists, tracepoints, shutdown handling, and log recovery buffer type encoding.

## Integration points
Metadata update code uses these helpers whenever btrees, superblocks, inode clusters, dquot blocks, and realtime superblocks are read or modified inside transactions. Recovery depends on the buffer type and cancel flags set here to decide verifier attachment and replay behavior.

## Risks
Risks include stale buffer reuse, incorrect recursion accounting, missing verifier ops on transactional reads, logging ordered buffers after dirty ranges were recorded, and failing to force shutdown on metadata read corruption in dirty transactions. Inode and dquot buffer marking must remain consistent with recovery rules.

## Test/build signals
Useful signals are XFS metadata stress, log recovery replay after crashes, CRC verifier fault injection, quota buffer recovery, inode allocation/free tests, and debug builds that exercise assertions around buffer flags, refcounts, and transaction ownership.
