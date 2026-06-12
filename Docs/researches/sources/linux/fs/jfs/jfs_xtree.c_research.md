# Research: sources/linux/fs/jfs/jfs_xtree.c

## Purpose
`jfs_xtree.c` implements the JFS extent allocation descriptor B+ tree. It maps logical file offsets to physical extents, inserts and appends new extents, updates not-recorded extents into recorded extents, initializes per-inode extent roots, and truncates extent trees while coordinating with JFS journaling, quota accounting, metapages, and block allocation maps.

## Important APIs and Data Structures
The public APIs are `xtLookup`, `xtInsert`, `xtExtend`, `xtUpdate`, `xtAppend`, `xtInitRoot`, `xtTruncate`, and `xtTruncate_pmap`. Internal helpers include `xtSearch`, `xtSplitUp`, `xtSplitPage`, `xtSplitRoot`, and `xt_getpage`.

The core records are `xad_t` entries stored in `xtpage_t` or the inode-inline `xtroot_t`. `XT_PUTENTRY`, `XADoffset`, `XADlength`, and `XADaddress` encode logical offset, length, address, and flags. `struct btstack` records the traversal path for insertion and split propagation. `struct xtsplit` carries the pending inserted entry plus preallocated index-page extents. Transaction locks use `struct tlock` with `struct xtlock` low/high watermarks.

## Control Flow
Lookup calls `xtSearch`, then uses the returned pinned leaf and comparison result to return either a hole length up to the next extent or a physical address derived from the matching XAD. `xtSearch` descends from root block zero, uses a sequential-access shortcut when `JFS_IP(ip)->btorder` permits, otherwise binary-searches each page, and records parent frames for later split propagation.

Insertion searches with `XT_INSERT`, allocates data blocks through `dbAlloc` if the caller did not provide an address, and either shifts entries in a non-full leaf or calls `xtSplitUp`. Splitting allocates index blocks, splits root or non-root pages, links sibling pages, logs modified entry ranges, and walks parent frames inserting router entries until no further split is needed or the root splits.

`xtExtend` grows an existing contiguous extent, splitting overflow beyond `MAXXLEN` into a following entry. `xtUpdate` replaces all or part of a not-recorded/compressed extent, coalescing with adjacent recorded extents where possible and performing two-way or three-way splits when the replacement covers the middle of an existing XAD. `xtAppend` is optimized for bottom-up contiguous append allocation.

Truncation walks the tree backward. `xtTruncate` edits the tree and frees blocks according to `COMMIT_PWMAP` or `COMMIT_WMAP`, limiting each transaction to `MAX_TRUNCATE_LEAVES`. `xtTruncate_pmap` logs persistent-map freeing for zero-link files while preserving the working map and tree for open handles.

## Dependencies
This file depends on JFS metapage access, transaction logging, quota operations, block allocation (`dbAlloc`, `dbFree`, `dbAllocBottomUp`), map freeing (`txFreeMap`), and inode state in `JFS_IP` and `JFS_SBI`. It includes Linux VFS, module, quota, and seq-file headers plus JFS headers for btree, dmap, dinode, superblock, and debug support.

## Integration Points
Namespace operations in `namei.c` call `xtInitRoot`, `xtInsert`, `xtTruncate`, and `xtTruncate_pmap` for file creation, symlink allocation, unlink, and rename cleanup. `resize.c` calls `xtAppend` to grow the block map file during online resize. The file exports statistics through `jfs_xtstat_proc_show` when `CONFIG_JFS_STATISTICS` is enabled.

## Risks
The code is sensitive to endian conversions, metapage pin lifetimes, and tree invariants such as `nextindex <= maxentry`. Split error recovery must avoid leaking allocated data or index blocks; not all allocation undo paths are equally detailed. Truncation deliberately stops after a bounded number of leaves, so callers must commit and continue. Corrupt page headers trigger `jfs_error`, which may remount read-only or panic depending on mount policy.

## Test/Build Signals
Build coverage requires JFS enabled and depends on `jfs_xtree.h` declarations matching these definitions. Runtime signals include successful create/write/read/truncate flows, sparse-file lookup behavior, large fragmented file truncation without tlock exhaustion, online resize of the bmap file, and optional `/proc` statistics when JFS statistics are configured.
