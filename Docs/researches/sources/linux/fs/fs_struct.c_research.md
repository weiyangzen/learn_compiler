# Research: sources/linux/fs/fs_struct.c

## Purpose
`fs_struct.c` owns task filesystem context state: current root, current working directory, umask, sharing, copying, and release. It provides primitives used by process exit, `unshare`, `chroot`, and root/pwd updates.

## Important APIs and Data Structures
The key data structure is `struct fs_struct`, which contains `root`, `pwd`, `users`, `in_exec`, `umask`, and a seqlock `seq`. Important APIs are `set_fs_root()`, `set_fs_pwd()`, `chroot_fs_refs()`, `free_fs_struct()`, `exit_fs()`, `copy_fs_struct()`, and `unshare_fs_struct()`. The file also defines `init_fs`.

## Control Flow
`set_fs_root()` and `set_fs_pwd()` take a reference on the new path, replace the stored path under the fs seqlock, then drop the old path. `copy_fs_struct()` allocates from `fs_cachep`, initializes counters and seqlock, then snapshots root and pwd from the old context under its seqlock. `exit_fs()` detaches the task from its fs context under the task lock and frees it if the last user exits. `unshare_fs_struct()` copies the current fs context, swaps it into `current`, and drops the old shared reference. `chroot_fs_refs()` scans all tasks and rewrites root/pwd references matching an old root to a new root.

## Dependencies
This file uses task locking and `tasklist_lock`, path refcounting (`path_get()`/`path_put()`), slab allocation through `fs_cachep`, seqlocks, and process iteration helpers.

## Integration Points
The functions are used by process lifecycle code, namespace/chroot operations, and any VFS path operation that changes task root or cwd. `unshare_fs_struct()` is exported GPL-only for kernel users that must detach a shared filesystem context.

## Risks
Path refcounts must match every replacement and copy. `chroot_fs_refs()` touches every process thread and must coordinate task locking with fs seqlocks. Readers of root/pwd elsewhere rely on seqlock consistency; changing locking assumptions here risks stale path use or leaks.

## Test/Build Signals
Relevant signals are process lifecycle tests, chroot/pivot-root scenarios, `unshare(CLONE_FS)` behavior, and lockdep reports around task locks and seqlocks. Refcount leaks would appear in path or mount reference diagnostics.
