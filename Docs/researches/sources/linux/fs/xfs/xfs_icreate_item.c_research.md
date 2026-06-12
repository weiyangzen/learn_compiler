# Research: sources/linux/fs/xfs/xfs_icreate_item.c

## Purpose
`xfs_icreate_item.c` implements the logical log item for newly initialized inode chunks. It records inode chunk initialization compactly in the journal and replays it during recovery by stamping inode cluster buffers.

## Important APIs/Data Structures
- `xfs_icreate_cache` is the slab cache for `struct xfs_icreate_item`.
- `struct xfs_icreate_item` embeds `struct xfs_log_item` and `struct xfs_icreate_log`.
- `xfs_icreate_item_ops` supplies size, format, and release callbacks with `XFS_ITEM_RELEASE_WHEN_COMMITTED`.
- `xfs_icreate_log` allocates, initializes, formats, joins, and dirties an icreate log item in a transaction.
- `xlog_icreate_item_ops` provides recovery reorder and pass2 replay callbacks.

## Control Flow
- Runtime inode allocation calls `xfs_icreate_log` with AG, AG block, inode count, inode size, extent length, and generation.
- Formatting emits one `XLOG_REG_TYPE_ICREATE` vector containing `struct xfs_icreate_log`.
- Recovery validates type, size, AG number, AG block, inode size, count, extent length, allocation geometry, count/length consistency, and cancellation state.
- If no relevant inode cluster buffers were cancelled, recovery calls `xfs_ialloc_inode_init` to initialize the inode chunk buffers.

## Dependencies
- Depends on XFS transaction/log item infrastructure, log recovery, inode allocation geometry, buffer cancellation tracking, and tracepoints.
- Uses big-endian on-log fields from `xfs_log_format.h`.
- Recovery depends on `xfs_ialloc_inode_init` and geometry from `M_IGEO(mp)`.

## Integration Points
- Inode allocation records icreate items so recovery can reconstruct initialized inode buffers before replaying later inode item modifications.
- Recovery reorders icreate items into the buffer-list phase via `XLOG_REORDER_BUFFER_LIST`.
- Slab cache lifecycle is external; this file declares and uses the cache pointer.

## Risks
- Recovery validation is strict because bogus geometry can initialize the wrong disk area.
- Partial cancellation is warned about and currently causes conservative skip behavior; comments note future refinement if multi-chunk icreate usage appears.
- `GFP_KERNEL | __GFP_NOFAIL` allocation assumes transaction context cannot tolerate failure.
- The count/length check depends on inode-per-block geometry; mismatches signal corrupt log content.

## Test/Build Signals
- Build requires `struct xfs_icreate_log`, log item operation types, and recovery operation registration.
- Recovery tests should replay valid icreate records, corrupted fields, cancelled buffers, sparse/full chunk lengths, and unsupported lengths.
- Tracepoints `xfs_log_recover_icreate_*` signal recovery and cancellation behavior.
