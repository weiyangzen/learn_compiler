# Research: sources/linux/fs/ocfs2/locks.c

## Purpose
Implements userspace file locking support for OCFS2, bridging VFS flock/POSIX lock requests to OCFS2 cluster file locks or plocks while preserving local-only mount behavior.

## Important APIs/data structures
- `ocfs2_flock()` handles BSD `flock()` style locks.
- `ocfs2_lock()` handles POSIX byte-range locks through the cluster plock layer.
- `ocfs2_do_flock()` converts flock requests into OCFS2 file locks and VFS lock state.
- `ocfs2_do_funlock()` releases OCFS2 file lock state and VFS flock state.
- `struct ocfs2_file_private` provides `fp_mutex` and `fp_flock` lock resource state.

## Control flow
For local mounts or `localflocks`, flock requests are delegated directly to `locks_lock_file_wait()`. Clustered flock validates `FL_FLOCK`, chooses protected-read or exclusive level based on write lock state, treats non-blocking commands as trylocks, and serializes per-file work with `fp_mutex`. If an existing lock is attached at a different level, it first unlocks the VFS flock and OCFS2 file lock, then reacquires at the new level. On successful OCFS2 cluster file lock acquisition, it installs the VFS flock; on VFS failure it releases the cluster lock.

POSIX locks validate `FL_POSIX` and call `ocfs2_plock()` with the cluster connection and inode block number, leaving distributed byte-range semantics to the plock stack.

## Dependencies
The file depends on Linux filelock/fcntl APIs, cluster mask logging, OCFS2 DLM glue, file-private lock helpers, inode private state, and mount options from the OCFS2 superblock.

## Integration points
OCFS2 file operation tables call `ocfs2_flock()` and `ocfs2_lock()` for user-visible locking. `ocfs2_populate_inode()` chooses file operations with or without plock support based on mount options, local mount state, and stack plock support.

## Risks
Flock conversion is not atomic when changing levels; the code intentionally unlocks and retries at the requested level. Non-blocking cluster lock failure maps `-EAGAIN` to `-EWOULDBLOCK`. The per-file mutex is required to keep VFS and OCFS2 cluster lock state aligned. POSIX locks require a cluster stack with plock support unless the no-plock file operations are selected elsewhere.

## Test/build signals
Build needs Linux filelock APIs and OCFS2 DLM/file lock helpers. Runtime tests should cover blocking and non-blocking flock, lock upgrade/downgrade, unlock, localflocks behavior, POSIX byte-range locks across nodes, and error mapping when a trylock cannot be acquired.
