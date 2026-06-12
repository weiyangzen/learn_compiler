# Research: sources/linux/fs/xfs/scrub/dir.c

## Purpose
`dir.c` scrubs XFS directory metadata. It validates directory btree structure, directory data/free-space metadata, each directory entry's name/inode/lookup consistency, file type, and parent-pointer back-reference when parent pointers are enabled.

## Important APIs/Data Structures
- `xchk_setup_directory()` chooses repair setup when allowed, then calls inode-content setup.
- `struct xchk_dirent` stores deferred parent-pointer checks for entries whose child inode could not be locked immediately.
- `struct xchk_dir` stores scrub context, parent-pointer lookup args, deferred entry/name stores (`xfarray`, `xfblob`), revalidation state, and name buffers.
- `xchk_directory()` is the main scrub entry point.
- `xchk_dir_rec()` validates directory leaf btree records against data entries and hashes.
- `xchk_directory_blocks()` checks data block bestfree arrays, leaf1 bestfree tables, and free-block bestfree tables.
- `xchk_dir_actor()` validates each readdir entry.
- `xchk_dir_looks_zapped()` identifies directories whose data forks were reset by inode repair.

## Control Flow
`xchk_directory()` rejects nondirectories and zapped directories, checks minimum size, runs the DA btree walker for leaf/hash structure, scans mapped directory data/free blocks for bestfree consistency, then walks all names in the directory. During the name walk, it validates inode numbers, names, dot/dotdot rules, hash lookup consistency, child inode availability, file type, and parent pointers.

Parent-pointer checks use a fast path that tries to lock child IOLOCK and ILOCK without blocking. If locking fails, the dirent name and inode are stashed. After the main walk, deferred dirents are revalidated and checked through slower lock-cycling logic.

## Dependencies
The file depends on directory format helpers, DA btree scrub, readdir helpers, parent pointer lookups, inode acquisition from `common.c`, xfile arrays/blobs, repair setup, health state, and tracepoints.

## Integration Points
Directory repair setup is invoked from `xchk_setup_directory` when repair might run. `xchk_dir_looks_zapped()` is reused by directory repair and dirtree code to avoid scanning invalidated forks. Parent-pointer validation integrates with `xfs_parent_lookup` and the attr fork.

## Risks
Directory locking is delicate because validating parent pointers requires touching child inodes while holding the parent directory lock. The deferred slow path must revalidate after lock cycling to avoid racing renames. Directory block parsing must avoid walking past corrupt block ends, and leaf entries with stale/null dataptrs must be handled without false corruption.

## Test/Build Signals
Tests should cover shortform, block, leaf, node, and free-block directory formats; bad bestfree data; wrong leaf hashes; invalid names/inodes; bad dot/dotdot entries; ftype mismatches; parent-pointer missing/mismatch; deferred slow-path locking; and zapped directory detection. Clean runs should mark the zapped health bit healthy.
