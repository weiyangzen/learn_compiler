# Research: sources/linux/fs/xfs/scrub/parent.c

## Purpose
This file scrubs parent relationships for XFS inodes. On older filesystems it validates directory `..` entries; on parent-pointer filesystems it validates parent-pointer xattrs against forward directory entries, dotdot consistency, and link counts.

## Important APIs/Data Structures
The entry points are `xchk_setup_parent`, `xchk_parent`, and `xchk_pptr_looks_zapped`. `struct xchk_parent_ctx` counts links from one parent directory during dotdot validation. `struct xchk_pptrs` manages parent-pointer scan state, deferred parent pointers in an `xfarray`, names in an `xfblob`, count totals, scratch `xfs_da_args`, and revalidation state. `struct xchk_pptr` stores a deferred parent-pointer record and name cookie.

## Control Flow
Without parent pointers, directory scrub looks up `..`, validates special roots, igets the alleged parent, locks it, walks its directory entries, and verifies that exactly one child entry points back when the target is linked. With parent pointers, scrub walks xattrs, parses parent records, igets and validates parent directories, and checks that each parent has the named child dirent. Lock-contentious parent pointers are stashed and later revalidated after slow locking. Directories also check that `..` matches at least one parent pointer, and all files compare parent-pointer counts against link-count expectations.

## Dependencies
The file depends on directory walking and lookup helpers, xattr walking, parent-pointer encoding/lookup, sparse arrays/blobs, inode locking, temporary repair-file detection, and scrub corruption reporting.

## Integration Points
`parent_repair.c` provides setup for repair-capable calls. `readdir.c` supplies forward directory checks. `listxattr` supplies parent-pointer scans. `xchk_pptr_looks_zapped` is used by other scrubbers such as nlinks to defer work when attr forks have been reset by inode repair.

## Risks
Main risks are lock contention, stale parent pointers after lock cycling, zapped directories or attr forks, self-referential parent pointers, metadata-vs-regular tree crossings, and special inode roots. The slow path records deferred checks and revalidates parent pointers before trusting them.

## Test/Build Signals
Runtime signals include `XFS_DATA_FORK` and `XFS_ATTR_FORK` corrupt/xref corrupt flags, incomplete status on timeouts or zapped dependencies, and tracepoints for deferred/slow parent-pointer checks.
