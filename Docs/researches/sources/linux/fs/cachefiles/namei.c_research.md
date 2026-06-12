# Research: sources/linux/fs/cachefiles/namei.c

## Purpose
`namei.c` handles CacheFiles path walking and namespace manipulation in the backing filesystem. It creates and validates directories, marks cache inodes as in-use, opens or creates backing files, commits tmpfiles, buries stale objects, and supports daemon cull/in-use queries.

## Important APIs and Data Structures
Public functions include `cachefiles_get_directory()`, `cachefiles_put_directory()`, `cachefiles_unmark_inode_in_use()`, `cachefiles_bury_object()`, `cachefiles_delete_object()`, `cachefiles_create_tmpfile()`, `cachefiles_look_up_object()`, `cachefiles_commit_tmpfile()`, `cachefiles_cull()`, and `cachefiles_check_in_use()`.

The key state marker is inode flag `S_KERNEL_FILE`, used to prevent userspace culling or deletion of active cache files and directories. Objects use `object->file`, `object->d_name`, volume fanout directories, and `CACHEFILES_OBJECT_USING_TMPFILE`.

## Control Flow
Directory lookup uses `start_creating()`, creates missing directories after `cachefiles_has_space()`, applies LSM checks, marks the inode active, and validates required directory operations and xattr support.

Object lookup searches the selected fanout directory by cooked name. Missing objects create a tmpfile. Existing non-regular objects are buried as weird. Existing regular files are marked in use, opened with `O_DIRECT`, checked for iter I/O support, initialized for on-demand if needed, then checked against xattr coherency.

Tmpfiles are created in the fanout directory with `kernel_tmpfile_open()`, sized to the rounded object size, and linked into place later by `cachefiles_commit_tmpfile()`, replacing stale pre-existing names if necessary.

Cull paths look up victims under daemon current working directory, reject `S_KERNEL_FILE` inodes, then unlink files or rename directories to the graveyard.

## Dependencies
The file depends on Linux VFS creation/removal helpers, dentry locking helpers, LSM path checks, CacheFiles xattr coherency, on-demand initialization, FS-Cache counters, and cache free-space checks.

## Integration Points
`cache.c` uses directory helpers for root cache setup. `interface.c` uses lookup, tmpfile, commit, and delete helpers for cookie lifecycle. `daemon.c` uses cull and in-use helpers. `volume.c` uses directory helpers for volume and fanout setup.

## Risks
Inode active marking is critical. Incorrect `S_KERNEL_FILE` handling could let the daemon cull live objects or keep dead objects uncullable. Rename-to-graveyard must avoid directory loops, mountpoints, and cross-directory locking failures. Tmpfile commit races with another creator are handled by unlink-and-retry but remain sensitive to VFS errors.

## Test and Build Signals
Signals include correct creation of `cache`, `graveyard`, volume directories, and 256 fanout directories; successful object reuse after coherency checks; stale object burial; cull returning `-EBUSY` for active files; and no VFS warnings on unbind, invalidation, or cachefilesd culling.
