# Research: sources/linux/fs/xfs/xfs_buf_item.h

## Purpose
Declares the buffer log item interface and in-core state used to journal XFS metadata buffers.

## Important APIs/Data Structures
The file defines buffer log item flags such as `XFS_BLI_HOLD`, `XFS_BLI_DIRTY`, `XFS_BLI_STALE`, `XFS_BLI_LOGGED`, `XFS_BLI_INODE_ALLOC_BUF`, `XFS_BLI_STALE_INODE`, `XFS_BLI_INODE_BUF`, and `XFS_BLI_ORDERED`. `struct xfs_buf_log_item` embeds the generic `struct xfs_log_item`, points to the owning `struct xfs_buf`, tracks flags, recursion, reference count, format count, a dynamic or embedded `xfs_buf_log_format` array, and the single embedded format. Public APIs cover initialization, release, dirty range logging, dirty-format checks, I/O completions, iovec validation, and invalidation reservation sizing.

## Control Flow
This header has no executable flow beyond the quota-disabled inline `xfs_buf_dquot_iodone` no-op. It defines the contract used by transactions: initialize an item for a buffer, mark byte ranges dirty, log or order the buffer, and let commit/writeback/recovery callbacks finish ownership.

## Dependencies
Forward-declares `struct xfs_buf` and `struct xfs_mount`; implementation users require XFS log format, transaction, and buffer definitions. Quota-specific I/O completion is conditional on `CONFIG_XFS_QUOTA`.

## Integration Points
Included by buffer transaction code, log item code, quota flushing, memory-backed buffer support, and buffer item recovery. The flag constants are also used by transaction buffer APIs to encode behavior.

## Risks
Flags have journal-visible consequences even though they are in-core names; changing meanings can break stale cancellation, inode buffer replay, or ordered buffer handling. The format array lifetime must match `bli_format_count`.

## Test/Build Signals
Compilation catches missing function definitions and quota conditional mismatches. Runtime signals come from buffer transaction tests, log recovery, quota flushes, and assertions around stale or dirty buffer state.
