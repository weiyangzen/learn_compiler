# Research: sources/linux/fs/xfs/xfs_bmap_util.h

## Purpose
`xfs_bmap_util.h` declares higher-level XFS block mapping utility APIs used by ioctl, fallocate, writeback cleanup, inode cleanup, and defragmentation paths.

## Important APIs/Data Structures
- `xfs_bmap_rtalloc` is declared for realtime builds and stubbed to `-EFSCORRUPTED` otherwise.
- `struct kgetbmap` is the kernel-side getbmap output record.
- `xfs_getbmap` exposes extent reporting.
- Space manipulation APIs include `xfs_alloc_file_space`, `xfs_free_file_space`, `xfs_collapse_file_space`, `xfs_insert_file_space`, and `xfs_flush_unmap_range`.
- EOF cleanup APIs include `xfs_can_free_eofblocks` and `xfs_free_eofblocks`.
- `xfs_swap_extents`, `xfs_fsb_to_db`, `xfs_bmap_count_leaves`, and `xfs_bmap_count_blocks` expose utility functions implemented in `xfs_bmap_util.c`.

## Control Flow
The header defines the callable surface. The only inline control flow is the non-realtime `xfs_bmap_rtalloc` stub, which treats attempted realtime allocation without realtime support as corruption.

## Dependencies
It depends on XFS inode, mount, transaction, bmap extent, allocation, and zone allocation types. It also depends on realtime configuration for the `xfs_bmap_rtalloc` selection.

## Integration Points
Callers across XFS use this header for mapping reports, fallocate-like operations, writeback delalloc cleanup, EOF block cleanup, and swapext. The prototypes also expose selected functions from `xfs_bmap.c` that are only needed by the utility implementation.

## Risks
The API accepts byte ranges and fork identifiers, so callers must pass properly rounded and locked ranges according to each function's contract. The realtime stub intentionally returns corruption, so build configuration must match filesystem feature usage.

## Test/Build Signals
Compile with and without `CONFIG_XFS_RT`. Runtime tests should exercise each public range operation through its user-visible path and ensure non-RT builds cannot attempt RT allocations silently.
