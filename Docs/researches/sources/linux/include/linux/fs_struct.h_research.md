# Research: sources/linux/include/linux/fs_struct.h

## Purpose
`fs_struct.h` defines per-task filesystem context: root path, current working directory, umask, and sharing state.

## Important APIs/Data Structures
`struct fs_struct` contains `users`, a `seqlock_t seq`, `umask`, `in_exec`, and `struct path root, pwd`. External APIs manage lifecycle and mutation: `exit_fs()`, `set_fs_root()`, `set_fs_pwd()`, `copy_fs_struct()`, `free_fs_struct()`, and `unshare_fs_struct()`. Inline helpers `get_fs_root()` and `get_fs_pwd()` take seqlock-protected path references, while `current_umask()` reads `current->fs->umask`.

## Control Flow
Tasks share or copy an `fs_struct`; chroot/chdir updates root or pwd; readers take a seqlock-protected snapshot and pin the returned path.

## Dependencies
It includes scheduler, path, spinlock, and seqlock headers.

## Integration Points
Process creation, exec, chroot, chdir, path resolution, and filesystem syscalls all rely on this structure.

## Risks
Path references must be pinned while protected by the sequence lock. Sharing and unsharing mistakes can leak cwd/root changes across threads unexpectedly.

## Test/Build Signals
Process, chdir/chroot, clone/unshare, and umask tests exercise it. Locking bugs show up as path lifetime issues or sequence-lock warnings.
