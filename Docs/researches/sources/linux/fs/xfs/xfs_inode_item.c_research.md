# Research: sources/linux/fs/xfs/xfs_inode_item.c

## Purpose
`xfs_inode_item.c` implements the XFS inode log item. It formats dirty inode state into journal vectors, pins/unpins inodes, coordinates inode cluster buffer attachment and writeback, manages AIL interactions, and aborts or completes inode flushes.

## Important APIs/Data Structures
- `xfs_ili_cache` is the slab cache for `struct xfs_inode_log_item`.
- `struct xfs_inode_log_item` tracks the common log item, owner inode, transaction dirty flags, lock release flags, flush synchronization lock, fields to log, last flushed fields, flush LSN, and fsync/datasync commit sequence numbers.
- `xfs_inode_item_ops` supplies sort, precommit, size, format, pin, unpin, release, committed, push, and committing callbacks.
- Public functions include `xfs_inode_item_init`, `xfs_inode_item_destroy`, `xfs_buf_inode_iodone`, `xfs_iflush_abort`, `xfs_iflush_shutdown_abort`, and `xfs_inode_item_format_convert`.

## Control Flow
- Transactions dirty inode log items; precommit updates VFS time state, upgrades bigtime when possible, sanitizes realtime inherited hints, attaches the inode cluster buffer, and merges dirty fields into `ili_fields`.
- Size/format callbacks emit the inode log format, inode core, and optional data/attr fork vectors depending on fork formats and dirty flags.
- Commit pinning increments `i_pincount`; unpin decrements it, clears commit sequence numbers at zero, and wakes waiters.
- AIL push locks the cluster buffer and calls `xfs_iflush_cluster`, which flushes all eligible dirty inodes attached to that buffer into delayed-write buffers.
- Buffer I/O completion removes clean flushed inodes from AIL, clears flush state, drops buffer references, or aborts stale inodes.
- Shutdown/stale paths remove items from the AIL and clear buffer/list state through abort helpers.

## Dependencies
- Depends on XFS log item, transaction, AIL, buffer, inode fork, timestamp, verifier, realtime, and error infrastructure.
- Uses Linux `kvec`, inode timestamp/iversion helpers, device encoding, spinlocks, atomics, and list manipulation.
- Requires inode cluster buffers from `xfs_imap_to_bp` and fork serialization helpers from inode fork/bmap code.

## Integration Points
- `struct xfs_inode::i_itemp` points to this log item and is initialized for in-core inodes that need logging.
- `xfs_inode.c` flush paths call into inode item state and `xfs_iflush_cluster`.
- The AIL invokes `iop_push` to write dirty inodes back through cluster buffers.
- Log recovery uses `xfs_inode_item_format_convert` for old 32-bit inode log format records.

## Risks
- Precommit buffer attachment is deliberately late to preserve AGI/AGF/inode-cluster buffer lock order; moving it earlier can deadlock transactions.
- `ili_fields` and `ili_last_fields` are carefully coordinated so relogging does not lose fork data before the previous flush reaches disk.
- Stale inode cluster freeing races with AIL insertion, buffer unpin, and reclaim; `xfs_inode_item_committed` avoids inserting stale inodes into the AIL.
- Flush verification failures mark inode sickness and force shutdown through callers to avoid writing corrupt inode state.
- Fsync/datasync sequence tracking depends on pin/unpin clearing commit sequence numbers atomically with pin count reaching zero.

## Test/Build Signals
- Build coverage requires log format constants, fork formats, v2/v3 inode fields, bigtime/nrext64 support, and AIL APIs.
- Runtime tests should exercise core-only inode logging, extent/local/btree data and attr forks, device inodes, bigtime upgrades, stale cluster freeing, shutdown aborts, and 32-bit format conversion.
- Tracepoints for pin/unpin/push/flush plus AIL state and buffer I/O completion are primary diagnostic signals.
