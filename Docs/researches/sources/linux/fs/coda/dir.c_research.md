# Research: sources/linux/fs/coda/dir.c

## Purpose
This file implements Coda directory inode operations, directory file operations, dentry revalidation, permission checks, and inode revalidation after Venus invalidation flags.

## Important APIs/Data Structures
- `coda_dir_inode_operations` wires create, lookup, link, unlink, symlink, mkdir, rmdir, rename, permission, getattr, and setattr.
- `coda_dir_operations` wires directory read, iterate, open, release, and fsync.
- `coda_dentry_operations` provides revalidation and delete callbacks.
- `coda_permission()` performs cached or Venus-backed access checks.
- `coda_revalidate_inode()` refreshes attributes when Coda flags require it.
- `coda_venus_readdir()` parses Venus directory records when host `iterate_dir()` reports `-ENOTDIR`.

## Control Flow
Lookup rejects overlong names, creates the `.CONTROL` inode on root lookup, otherwise asks Venus for a fid and type and instantiates an inode. Mutating operations call the corresponding Venus helper, update parent directory mtime/link counts optimistically, instantiate or drop dentries, and flag replaced targets when needed. Root `.CONTROL` creation is blocked for normal create/mkdir/link operations.

Permission checks are non-RCU only: they reject `MAY_NOT_BLOCK`, reduce to read/write/exec bits, enforce execute mode locally, check the Coda permission cache, and call `venus_access()` on miss. Readdir first delegates to the container file with `iterate_dir()`; if Venus exposes a flat directory file instead, it reads `venus_dirent` records with `kernel_read()`, validates record lengths, skips dot entries, maps Coda d_type values, and emits entries.

Dentry revalidation drops or propagates stale flags. Inode revalidation fetches attributes from Venus, applies them, checks for inode-number/type surprises, flags children for flush, and clears stale flags.

## Dependencies
The file depends on VFS directory/dentry APIs, Coda Venus upcalls from `coda_psdev.h`, helpers from `coda_linux.h`, permission cache functions from `coda_cache.h`, internal fsync declaration from `coda_int.h`, and Coda protocol directory-entry constants.

## Integration Points
`cnode.c` assigns these operation tables to directory inodes. `cache.c` supplies permission and child invalidation support. `file.c` supplies shared open/release/fsync for directories. Venus userspace implements the server/cache-manager behavior behind every mutation and lookup.

## Risks
RCU lookup/permission paths return `-ECHILD`, so callers must retry in ref-walk mode. Directory link counts are adjusted optimistically and include Coda-specific handling for volume mount-point tricks. Readdir must defend against malformed Venus directory records. Dentries with elevated reference counts can remain apparently valid even when purge flags are set, relying on later deletion/revalidation.

## Test/Build Signals
Tests should cover `.CONTROL` lookup restrictions, long-name rejection, lookup ENOENT as negative dentry, create/mkdir/link/symlink/unlink/rmdir/rename flows, permission cache hit/miss, readdir through host directory and Venus flat file, malformed dirent handling, dentry purge/flush behavior, and inode revalidation after Venus downcalls.
