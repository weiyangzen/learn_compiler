# Research: sources/linux/fs/pidfs.c

## Purpose
`pidfs.c` implements the pidfd pseudo filesystem. It provides stable pidfd dentries/inodes, pidfd polling, fdinfo display, namespace and info ioctls, process-exit/coredump metadata, file-handle export/open support, trusted simple xattrs, and initialization of the internal pidfs mount.

## Important APIs/Data Structures
Important APIs include `pidfs_get_root()`, `pidfs_prepare_pid()`, `pidfs_add_pid()`, `pidfs_remove_pid()`, `pidfs_free_pid()`, `pidfd_pid()`, `pidfs_exit()`, `pidfs_register_pid()`, `pidfs_alloc_file()`, and `pidfs_init()`. Core data includes `struct pidfs_attr`, `struct pidfs_anon_attr`, the global `pidfs_ino_ht` rhashtable, `pidfs_root_path`, `pidfs_mnt`, `pidfs_file_operations`, `pidfs_inode_operations`, `pidfs_export_operations`, and trusted xattr handlers.

## Control Flow
Pid allocation initializes pidfs fields, assigns a 64-bit inode identifier, and inserts the pid into a hashtable. `pidfs_alloc_file()` obtains a stashed dentry for the pid, registers pidfs metadata if needed, opens it as an `O_RDWR` pidfd, and restores internal pidfd flags stripped by open. Poll waits on `pid->wait_pidfd` and reports exit readiness. Ioctls validate commands, return inode generation/version, return `PIDFD_GET_INFO`, or open namespace fds after task lookup and ptrace checks. On task exit, `pidfs_exit()` records exit/cgroup data with memory ordering and marks attr bits for later `PIDFD_GET_INFO`.

## Dependencies
The file depends on anon inode helpers, pseudo filesystem infrastructure, stashed dentry helpers, exportfs, pid/task lifetime APIs, pid namespaces, proc fdinfo, namespace open helpers, ptrace permission checks, cgroups, coredump hooks, rhashtable, simple xattrs, cookie-based inode ids, and uapi pidfd definitions.

## Integration Points
Process creation/free paths call pidfs prepare/add/remove/free helpers. pidfd system call paths allocate files through `pidfs_alloc_file()`. `/proc/self/fdinfo` uses `.show_fdinfo`. Namespace pidfd ioctls integrate with nsfs via `open_namespace()`. Exportfs/open-by-handle support decodes pidfs file handles back to live pids visible in the caller's pid namespace hierarchy.

## Risks
Lifetime and concurrency are subtle: `pid->attr`, stashed dentries, rhashtable entries, exit recording, and pid references must remain synchronized. `PIDFS_PID_DEAD` prevents pidfds for reaped tasks with no exit information. Namespace ioctls must enforce ptrace and hierarchy checks. 32-bit inode wrap requires generation numbers for stable comparison. Autokill release behavior must avoid unsupported task classes.

## Test/Build Signals
Tests should cover pidfd poll on exit, `PIDFD_GET_INFO` before and after exit/coredump, fdinfo across pid namespaces, namespace ioctls with permission failures, `FS_IOC_GETVERSION`, pidfd file-handle encode/open, stale/reaped pid behavior, trusted xattr set/list/free, PIDFD_AUTOKILL release, and both 32-bit and 64-bit inode-number configurations.
