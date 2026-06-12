# Research: sources/linux/fs/lockd/svcsubs.c

## Purpose
`svcsubs.c` provides shared lockd server support routines for `nlm_file` lookup, file handle hashing, VFS file open/close delegation, resource traversal, and bulk cleanup by host, superblock, or server IP. It is the file-state owner behind the procedure handlers and blocked-lock engine.

## Important APIs/Data Structures
The global file table is `nlm_files[FILE_NRHASH]`, protected by `nlm_file_mutex`. Files are keyed by NFS file handle via `file_hash()` and stored as `struct nlm_file` objects with open `struct file *` entries for read/write modes, a refcount-like `f_count`, blocked-list and share state.

Important exported APIs are `lock_to_openmode()`, `nlm_lookup_file()`, `nlm_release_file()`, `nlmsvc_mark_resources()`, `nlmsvc_free_host_resources()`, `nlmsvc_invalidate_all()`, `nlmsvc_unlock_all_by_sb()`, and `nlmsvc_unlock_all_by_ip()`.

## Control Flow
`nlm_lookup_file()` hashes the request file handle, locks the file table, reuses an existing `nlm_file` when found, or allocates a new one. It opens the backing export file through `nlmsvc_ops->fopen()` in the requested read/write mode and converts open failures into NLM internal statuses such as drop-reply, stale-fh, or failed. A successful lookup increments `f_count`.

`nlm_release_file()` decrements `f_count` and calls `nlm_file_inuse()` to see whether VFS locks, blocked locks, or shares still reference the file. If not, `nlm_delete_file()` closes VFS files via `nlmsvc_ops->fclose()`, removes the hash entry, and frees the object. Cleanup flows call `nlm_traverse_files()`, which temporarily references each file, invokes block/share/lock traversal predicates, and removes files that become unused.

## Dependencies
This file depends on NFS handle comparison, SUNRPC service request context, VFS lock context APIs, `nlmsvc_ops` from `svc.c`, blocked-lock traversal from `svclock.c`, share traversal from `svcshare.c`, and host structures from `lockd.h`. It uses `vfs_lock_file()` to unlock locks on both read and write file objects.

## Integration Points
Procedure handlers use `nlm_lookup_file()` before invoking VFS lock operations. `nlmsvc_free_host_resources()` is called from FREE_ALL and host reboot cleanup. `nlmsvc_unlock_all_by_sb()` and `nlmsvc_unlock_all_by_ip()` are exported for other kernel components to release lockd state during filesystem or address teardown.

## Risks
The code cannot rely on perfect reference accounting because generic VFS locking can split and merge locks without lockd callbacks; `nlm_file_inuse()` therefore walks VFS lock lists and must stay in sync with `nlmsvc_lock_operations`. Cleanup traversal drops `nlm_file_mutex` while inspecting a file, so temporary `f_count` increments are critical. `nlm_do_fopen()` can block, and failures decide whether the RPC reply is delayed or failed.

## Test/Build Signals
Build signals include exported symbols resolving for server cleanup users. Runtime tests should cover lookup of the same file in read and write modes, stale filehandle conversion, release after lock/share removal, FREE_ALL cleanup, unmount cleanup by superblock, and address cleanup by IP. Warning strings about unknown files or unlock failures are important failure signals.
