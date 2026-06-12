# Research: sources/linux/fs/xfs/scrub/metapath.c

## Purpose
`metapath.c` scrubs and repairs metadata directory tree paths. For metadir filesystems, it verifies that expected path components under metadata directories point to the intended metadata inode.

## Important APIs/Data Structures
`struct xchk_metapath` stores scrub context, lookup name, directory update state, owned path string, parent directory inode and lock flags, link/unlink reservations, parent pointer args, and scratch xattr args. Public functions are `xchk_setup_metapath`, `xchk_metapath`, and, under online repair, `xrep_metapath`.

## Control Flow
Setup rejects non-metadir or generation-specific requests, maps scrub metapath selectors to rtgroup/quota directory or file inodes, installs the target inode, and records the parent/path. Scrub allocates an empty transaction, locks parent and child, looks up the expected name, and marks the target corrupt if the entry is missing or points elsewhere. Repair ensures parent pointer attr storage if needed, then loops trying to create the correct link; if another child owns the name, it removes that incorrect dirent and retries.

## Dependencies
This file depends on metadir feature state, realtime group inode tables, quota inode tables, directory lookup/update helpers, parent pointer support, attr fork creation, transaction reservations, and scrub locking helpers.

## Integration Points
It validates metadir exposure of realtime bitmap/summary/rmap/refcount files and quota directory/files. Repair must run after other repairs because it creates its own transactions and lock sequences.

## Risks
Parent directory corruption can block reliable lookup or repair. Link/unlink loops must handle races where the alleged child changes. Parent pointer removal is conditional and must agree with directory updates.

## Test/Build Signals
Tests should cover metadir probe, absent feature, missing rt/quota inodes, correct path lookup, wrong-child dirents, parent pointer filesystems, and online repair recreating/removing entries.
