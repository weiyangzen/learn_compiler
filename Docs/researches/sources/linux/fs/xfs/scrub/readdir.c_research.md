# Research: sources/linux/fs/xfs/scrub/readdir.c

## Purpose
This file provides scrub-specific directory iteration, lookup, and parent-pointer locking helpers. It gives scrub and repair code a common way to inspect shortform, block, leaf, and node directories under the caller's inode lock.

## Important APIs/Data Structures
Public APIs are `xchk_dir_walk`, `xchk_dir_lookup`, and `xchk_dir_trylock_for_pptrs`. The callback type is declared in `readdir.h`. Internal walkers include `xchk_dir_walk_sf`, `xchk_dir_walk_block`, `xchk_read_leaf_dir_buf`, and `xchk_dir_walk_leaf`.

## Control Flow
`xchk_dir_walk` checks shutdown state, asserts the target is a locked directory, detects directory format with `xfs_dir2_format`, and dispatches to the relevant walker. Shortform walking synthesizes dot and dotdot before iterating embedded entries. Block walking reads the block directory buffer and scans entries while skipping free regions. Leaf/node walking reads mapped data blocks below `XFS_DIR2_LEAF_OFFSET` and iterates entries across buffers. `xchk_dir_lookup` builds `xfs_da_args` and calls `xfs_dir_lookup_args`. `xchk_dir_trylock_for_pptrs` repeatedly tries safe IOLOCK/ILOCK acquisition for parent-pointer cross-checks.

## Dependencies
The file depends on XFS directory format helpers, bmap extent lookup for leaf directories, transactions, buffer release, scrub locking helpers, and directory geometry.

## Integration Points
Nlinks scrub, parent scrub/repair, and orphanage adoption use directory walking and lookup. The parent-pointer slow path uses `xchk_dir_trylock_for_pptrs` to avoid deadlocks in potentially corrupt directory graphs.

## Risks
The walkers assume callers hold an appropriate ILOCK and that directory verifiers/buffer reads protect structural correctness. Buffer-cache aliasing is not handled here. The pptr trylock helper can return timeout/incomplete under `XCHK_TRY_HARDER` or `-EDEADLOCK` to trigger caller retries.

## Test/Build Signals
Runtime signals include directory read/lookup errno values, callback return values, and incomplete flags from locking timeouts. Directory format coverage should exercise shortform, block, leaf, and node directories.
