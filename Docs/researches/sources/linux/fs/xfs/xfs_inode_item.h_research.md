# Research: sources/linux/fs/xfs/xfs_inode_item.h

## Purpose
`xfs_inode_item.h` declares the in-memory inode log item structure and the public helpers needed to initialize, destroy, abort, and convert inode log items.

## Important APIs/Data Structures
- `struct xfs_inode_log_item` embeds `struct xfs_log_item` and stores the owning inode, lock release flags, per-transaction dirty flags, flush-state spinlock, logged field masks, flush LSN, and commit sequence numbers.
- `xfs_inode_clean` tests whether an inode has no log item or no dirty logged fields.
- Public functions: `xfs_inode_item_init`, `xfs_inode_item_destroy`, `xfs_iflush_abort`, `xfs_iflush_shutdown_abort`, and `xfs_inode_item_format_convert`.
- `xfs_ili_cache` is the external slab cache for inode log items.

## Control Flow
- Inode setup initializes an inode log item when the inode participates in transactions.
- Transaction and flush code inspect `ili_fields`, `ili_last_fields`, and sequence numbers under `ili_lock`.
- Flush abort helpers are called from stale cluster freeing, shutdown, and buffer completion paths.
- Recovery can call the format converter to normalize old inode log format records.

## Dependencies
- Depends on log item types, XFS inode/mount forward declarations, `xfs_lsn_t`, `xfs_csn_t`, spinlocks, and kernel `kvec`.
- The dirty field bits come from XFS log format definitions.

## Integration Points
- `struct xfs_inode` stores `i_itemp` pointing at this structure.
- `xfs_inode.c`, `xfs_icache.c`, and transaction/log code rely on `xfs_inode_clean` and the exported helpers.
- The implementation in `xfs_inode_item.c` owns the operation callbacks and flush behavior.

## Risks
- `ili_lock` protects multiple fields that interact with flushing and dirtying; callers must not modify them unlocked.
- `xfs_inode_clean` is a quick predicate, not a full synchronization primitive for concurrent flush/dirty transitions.
- `ili_lock_flags` controls deferred inode unlock during transaction release; incorrect values can leak locks or unlock too much.

## Test/Build Signals
- Compile checks should catch layout/prototype drift against `xfs_inode_item.c`.
- Concurrency tests should focus on dirtying during flush, stale aborts, AIL push, and fsync sequence updates.
