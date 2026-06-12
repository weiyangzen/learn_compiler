# Research: sources/linux/include/linux/kernfs.h

## Purpose
`kernfs.h` defines the pseudo-filesystem infrastructure used to build sysfs-like hierarchies decoupled from VFS locking. It declares kernfs nodes, open-file state, file operations, root/mount context, and tree manipulation APIs.

## Important APIs and Data Structures
Core structures include `struct kernfs_global_locks`, `struct kernfs_node`, `struct kernfs_elem_dir`, `struct kernfs_elem_symlink`, `struct kernfs_elem_attr`, `struct kernfs_syscall_ops`, `struct kernfs_open_file`, `struct kernfs_ops`, and `struct kernfs_fs_context`. APIs cover node naming/path lookup, get/put references, root creation/destruction, dir/file/link creation, activation/show/remove/rename/setattr, poll/notify, xattrs, namespace support, superblock context, and initialization.

## Control Flow
Callers create a root, create deactivated or visible nodes, optionally enable namespace filtering, activate nodes, and serve file operations through seq/raw read, write, poll, mmap, and llseek callbacks. Open files are tracked per node under hashed mutexes to reduce contention. Removal and self-removal coordinate active references with visibility and lifetime.

## Dependencies
The header depends on list, mutex, IDR, lockdep, rbtrees, atomics, uid/gid, wait queues, rwsems, cacheline helpers, and many VFS forward declarations. `CONFIG_KERNFS` selects real APIs versus stubbed `-ENOSYS`/no-op fallbacks.

## Integration Points
Sysfs, cgroupfs-like users, device model hierarchies, namespace-aware virtual filesystems, and exportfs-supporting pseudo filesystems integrate through kernfs roots and operations.

## Risks
`struct kernfs_node` internals are mostly private; direct parent/name/element access can race without references and active protection. Namespace enabling requires an empty directory. Prealloc is incompatible with seq_show. Write atomicity depends on `atomic_write_len`.

## Test/Build Signals
Build signals include `CONFIG_KERNFS` and non-kernfs stub builds. Runtime signals include sysfs/cgroup hierarchy operations, namespace filtering, open-file notification, poll behavior, xattrs, removal races, and mount/unmount lifecycle tests.
