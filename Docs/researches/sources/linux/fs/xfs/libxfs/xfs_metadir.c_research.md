# Research: sources/linux/fs/xfs/libxfs/xfs_metadir.c

## Purpose
Implements the metadata directory tree abstraction for looking up, creating, linking, committing, cancelling, and making metadata inodes stored under special filesystem metadata directories.

## Important APIs and Data Structures
Uses `struct xfs_metadir_update`, `struct xfs_name`, `struct xfs_da_args`, `struct xfs_dir_update`, and `struct xfs_icreate_args`. Public APIs include `xfs_metadir_load`, `xfs_metadir_start_create`, `xfs_metadir_create`, userspace-only `xfs_metadir_start_link` and `xfs_metadir_link`, `xfs_metadir_commit`, `xfs_metadir_cancel`, and `xfs_metadir_mkdir`.

## Control Flow
Lookup builds directory args, checks that the parent is a directory, performs a directory lookup, verifies the inode number and optional file type, and returns the inode number. Create start allocates parent-pointer args and a create transaction, then locks the parent directory. Create verifies the target name does not exist, allocates and initializes a new inode, marks it as a metadata file, joins the parent after possible transaction rolling, and creates the directory entry. Commit or cancel finalizes the transaction and tears down locks and parent-pointer state. `xfs_metadir_mkdir` wraps start, create, commit, and inode setup for subdirectory creation.

## Dependencies
Depends on directory lookup and update helpers, inode allocation and creation, transactions, parent pointer setup, metadata file flags, quota comments, health marking, tracepoints, and metadir feature predicates.

## Integration Points
Used by newer metadata-inode features that store special files in the metadata directory tree, excluding legacy realtime bitmap/summary and quota inodes noted in the file comments. It integrates metadata inode creation with parent-pointer logging and directory entry creation while preventing user exposure through metadata inode flags.

## Risks
Callers must hold and release update state exactly through commit or cancel; leaked locks or parent-pointer args would deadlock or leak memory. Files in the metadata directory tree currently cannot be unlinked, so lifecycle assumptions are narrower than normal directory code. Returning a new inode alongside an error requires callers to finish setup before releasing it.

## Test and Build Signals
Build signals require metadir, parent, directory, ialloc, and transaction helpers. Runtime coverage includes loading metadata files, creating metadata directories/files, duplicate-name rejection, shutdown returning `-EIO`, parent-pointer enabled filesystems, and cleanup paths after create errors.
