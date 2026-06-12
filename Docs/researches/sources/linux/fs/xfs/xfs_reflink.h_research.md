# Research: sources/linux/fs/xfs/xfs_reflink.h

## Purpose
`xfs_reflink.h` declares the XFS reflink and copy-on-write interface used by writeback, direct I/O completion, remap/clone/dedupe, inode flag maintenance, and realtime extent-size validation.

## Important APIs/Data Structures
- `xfs_can_free_cowblocks` checks inode dirty page, writeback, and direct-I/O state before allowing CoW fork cleanup.
- CoW allocation/conversion APIs include `xfs_reflink_allocate_cow`, `xfs_reflink_convert_cow`, `xfs_reflink_convert_cow_locked`, `xfs_reflink_end_cow`, and `xfs_reflink_end_atomic_cow`.
- Cleanup APIs include `xfs_reflink_cancel_cow_blocks`, `xfs_reflink_cancel_cow_range`, and `xfs_reflink_recover_cow`.
- Remap APIs include `xfs_reflink_remap_prep`, `xfs_reflink_remap_blocks`, `xfs_reflink_remap_range`, and `xfs_reflink_update_dest`.
- Flag/share-state APIs include `xfs_reflink_inode_has_shared_extents`, `xfs_reflink_clear_inode_flag`, and `xfs_reflink_unshare`.
- Realtime/atomic helpers include `xfs_reflink_supports_rextsize` and `xfs_reflink_max_atomic_cow`.

## Control Flow
The header separates public operations by phase: detect shared extents, allocate/convert CoW fork mappings before I/O, end CoW after successful I/O, cancel or recover orphaned CoW blocks, prepare and perform reflink remaps, and clear inode flags after unsharing. `xfs_can_free_cowblocks` is an inline safety gate used before freeing CoW fork state.

## Dependencies
Consumers must provide XFS inode, bmbt record, mount, transaction, file, and VFS inode/page-cache types. The inline helper depends on inode dirty state, mapping tags, writeback tags, and direct-I/O counters.

## Integration Points
`xfs_reflink.c` implements the declared operations. Writeback and iomap paths use CoW allocation and completion. VFS remap/clone/dedupe paths use remap prep and block remap functions. Realtime allocation and mount/grow code call realtime extent-size support checks.

## Risks
The safety check for freeing CoW blocks intentionally blocks cleanup while dirty/writeback/DIO state exists; bypassing it can free blocks still targeted by I/O. Public APIs require precise lock state and byte/fsblock conversions, so callers must honor implementation locking contracts.

## Test/Build Signals
Signals include reflink-enabled builds, buffered and direct CoW writes, atomic write CoW, clone/dedupe operations, truncation/cancellation of CoW extents, recovery of CoW leftovers, and realtime reflink extent-size validation.
