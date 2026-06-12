# Research: sources/linux/fs/xfs/libxfs/xfs_shared.h

## Purpose
This header gathers XFS declarations shared between kernel and userspace that do not fit in more specific shared headers. In this subset, it exposes buffer verifier ops, btree ops identity helpers, transaction flags, superblock modification flags, buffer cache reference weights, and computed inode geometry.

## Important APIs/Data Structures
- External `xfs_buf_ops` declarations include AG headers, btrees, realtime bitmap/summary, realtime superblock, realtime rmap/refcount btrees, superblocks, and remote symlinks.
- External `xfs_btree_ops` declarations and inline predicates identify allocation, inode, bmap, rmap, refcount, realtime rmap, realtime refcount, and optional in-memory rmap btrees.
- Transaction flags include dirty/sync/reserve/permanent-reservation state, lowspace mode, and realtime bitmap lock tracking.
- `XFS_TRANS_SB_*` flags identify superblock counters/fields modified through transaction code.
- Buffer reference constants guide cache retention priorities.
- `struct xfs_ino_geometry` stores mount-computed inode allocation and btree geometry.

## Control Flow
The only executable logic is inline pointer-comparison helpers for btree operation identity. In-memory btree predicates compile to real comparisons under `CONFIG_XFS_BTREE_IN_MEM` and constant false otherwise.

## Dependencies
The header relies on forward declarations for XFS buffer, mount, transaction, inode, btree ops, and transaction reservation types. Concrete verifier and btree ops are defined across libxfs implementation files, including several files in this work item.

## Integration Points
Many source files include this header to access verifier ops, btree type tests, transaction flags, and inode geometry. The realtime btree ops declared here are implemented by `xfs_rtrmap_btree.c` and `xfs_rtrefcount_btree.c`; superblock and symlink buffer ops are implemented by `xfs_sb.c` and `xfs_symlink_remote.c`.

## Risks
The identity helpers depend on unique global `xfs_btree_ops` objects; duplicated or wrapped ops would break type tests. Transaction flag meanings are cross-module contracts, so changing bit assignments can corrupt transaction behavior. Buffer reference constants influence cache behavior and should not be changed casually.

## Test/Build Signals
Compile/link failures reveal missing verifier or btree ops definitions. Runtime signals include btree code taking the expected type-specific paths, transaction state transitions, and buffer cache behavior for metadata buffers.
