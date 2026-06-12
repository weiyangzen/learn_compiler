# Research: sources/linux/fs/proc/fd.c

## Purpose
`fd.c` implements `/proc/<pid>/fd`, `/proc/<pid>/fdinfo`, and the per-file entries beneath those directories. It exposes task file descriptors as symlinks and fd metadata as regular seq files, with permissions tied to ptrace and same-thread-group rules.

## Important APIs/Data Structures
Externally consumed operation tables are `proc_fd_operations`, `proc_fd_inode_operations`, `proc_fdinfo_operations`, and `proc_fdinfo_inode_operations`, plus `proc_fd_permission()`. Important local helpers include `seq_show()`, `proc_fdinfo_permission()`, `tid_fd_mode()`, `tid_fd_update_inode()`, `tid_fd_revalidate()`, `proc_fd_link()`, `proc_fd_instantiate()`, `proc_lookupfd_common()`, `proc_readfd_common()`, `proc_readfd_count()`, and `proc_fdinfo_instantiate()`. `struct fd_data` carries fd number and file mode during instantiation.

## Control Flow
Lookup parses the dentry name as an fd number, gets the target task, verifies the fd exists with `tid_fd_mode()`, then instantiates either a symlink (`fd`) or regular info file (`fdinfo`). Directory reads iterate open fds with `fget_task_next()`, format numeric names, and use `proc_fill_cache()` to keep readdir and stat inode numbers coherent. Reading an fdinfo file calls `seq_show()`, which locks the task files table, looks up the file, snapshots flags including `O_CLOEXEC`, takes a file reference, and emits position, flags, mount id, inode number, locks, and optional file-specific fdinfo.

## Dependencies
The file depends on task file tables, fdtable locking, `fget_task()`/`fget_task_next()`, ptrace access checks, VFS dentry/link operations, file lock reporting, mount id lookup via `real_mount()`, proc pid helpers from `"internal.h"`, and shared declarations in `"fd.h"`.

## Integration Points
`base.c` installs these operation tables in both tgid and tid pid-entry arrays. The fd symlink path integrates with `proc_pid_link_inode_operations`, while fdinfo regular files use seq_file and file-specific `show_fdinfo` callbacks.

## Risks
The main risks are stale task/file lifetime and permission behavior. The code must hold task and files locks long enough to take a `struct file` reference, then release task references before formatting. `proc_fd_permission()` intentionally allows same-thread-group access to `/proc/self/fd` after setuid transitions, so changes can break libc and shell behavior. Revalidation must update inode ownership/mode as fd permissions change.

## Test/Build Signals
Build signals are procfs with fd table and file lock support. Runtime signals include accurate `/proc/self/fd` symlinks, fdinfo fields matching live file state, correct `O_CLOEXEC` reporting, permission denial for non-ptraceable tasks, same-thread-group access after credential changes, and stable directory iteration while fds are opened or closed concurrently.
