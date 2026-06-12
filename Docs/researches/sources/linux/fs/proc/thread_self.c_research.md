# Research: sources/linux/fs/proc/thread_self.c

## Purpose
Creates and resolves the persistent `/proc/thread-self` symlink to the caller's task directory within the current thread group.

## Important APIs/data structures
`proc_thread_self_get_link()` computes `<tgid>/task/<pid>` in the proc mount's PID namespace. `proc_thread_self_inode_operations` provides `.get_link`. `thread_self_inum` stores the allocated inode number. `proc_setup_thread_self()` installs the persistent symlink, and `proc_thread_self_init()` allocates its inode number.

## Control flow
Proc superblock setup allocates a `thread-self` dentry and symlink inode with root ownership, symlink mode, and a stable inode number. Link resolution maps the current task's TGID and PID through the mount PID namespace, allocates a formatted target string, and schedules it for delayed free.

## Dependencies
Depends on PID namespace helpers, scheduler task PID helpers, slab allocation, VFS symlink handling, and proc internal initialization.

## Integration points
`root.c` initializes the inode number at boot and installs the symlink for every proc mount. The link targets the `task` subdirectory populated by PID proc code.

## Risks
If the current thread has no PID in the mount namespace, link resolution returns `-ENOENT`. Allocation failure handling differs between normal and RCU path-walk contexts. The visible name is `thread-self` even though source symbols use `thread_self`.

## Test/build signals
Runtime signals include `/proc/thread-self` resolving to `/proc/<tgid>/task/<tid>`, correct behavior in nested PID namespaces, stable inode number assignment, and boot-time error logging on setup allocation failure.
