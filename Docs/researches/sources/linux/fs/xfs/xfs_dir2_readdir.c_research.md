# Research: sources/linux/fs/xfs/xfs_dir2_readdir.c

## Purpose
Implements XFS directory enumeration for shortform, block, leaf, and node-format directories, converting XFS directory entries into VFS `dir_emit` callbacks.

## Important APIs/Data Structures
`xfs_dir3_get_dtype` maps XFS filetype values to VFS `DT_*` values when the filesystem has ftype support. Internal readers include `xfs_dir2_sf_getdents`, `xfs_dir2_block_getdents`, `xfs_dir2_leaf_readbuf`, and `xfs_dir2_leaf_getdents`. Public `xfs_readdir` selects the correct format. Data structures include `struct xfs_da_args`, `struct dir_context`, `xfs_dir2_sf_hdr`, data entries/unused records, extent maps, and directory geometry.

## Control Flow
`xfs_readdir` validates shutdown/zapped state, initializes lookup args, and dispatches by directory format. Shortform emits synthetic `.` and `..` entries then walks inline entries. Block format reads the single data block, unlocks the inode, skips unused records and pre-position entries, validates names, and emits records. Leaf/node format scans mapped data blocks before the leaf area, maintains a readahead cursor, reads data buffers, skips holes/unused records, and updates `ctx->pos`.

## Dependencies
Depends on XFS inode forks, bmap extent lookup, dir2/dir3 geometry and verifier helpers, transaction buffer release, health marking, tracepoints, and Linux VFS directory iteration.

## Integration Points
Called by XFS file operations for `readdir`. It integrates with directory format detection, buffer verifiers, extent mapping, and VFS cookies via `ctx->pos`.

## Risks
Directory offsets are encoded cookies; incorrect masking or conversion can skip or repeat entries. Name validation failures mark directory attributes sick and return corruption. Lock transitions around buffer reads and readahead must avoid deadlocks while keeping mapping state stable.

## Test/Build Signals
Runtime signals include correct `ls`/`find` behavior across directory formats, stable seekdir/telldir cookies, tracepoints, and corruption errors for invalid names or verifier failures.
