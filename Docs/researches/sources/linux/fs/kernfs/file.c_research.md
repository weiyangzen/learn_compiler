# Research: sources/linux/fs/kernfs/file.c

## Purpose
This file implements regular file behavior for kernfs nodes: open, read, write, mmap, llseek, poll, release, notification, draining of active opens, and creation of file-type `kernfs_node` objects. It is the bridge between VFS `file_operations` and per-node `struct kernfs_ops` callbacks used by sysfs/cgroupfs-style virtual files.

## Important APIs/Data Structures
Key exported or shared APIs are `kernfs_file_fops`, `kernfs_generic_poll()`, `kernfs_notify()`, `kernfs_should_drain_open_files()`, `kernfs_drain_open_files()`, and `__kernfs_create_file()`. `struct kernfs_open_node` tracks all open files for one kernfs file, its poll event counter, wait queue, mmap count, and pending release count. `struct kernfs_open_file` instances are allocated per open and carry the active `kernfs_node`, `seq_file`, preallocated buffer, mmap wrapping state, and callback-private state.

## Control Flow
`kernfs_fop_open()` takes an active reference, checks cached operation availability, allocates a `kernfs_open_file`, sets up optional preallocation, opens a `seq_file`, links the open file into the node's `kernfs_open_node`, and invokes `ops->open()`. Reads use `seq_read_iter()` when `KERNFS_HAS_SEQ_SHOW` is set; otherwise `kernfs_file_read_iter()` allocates or locks a buffer, takes an active reference, invokes `ops->read()`, and copies data to the iterator. Writes copy user data into a NUL-terminated buffer, enforce `atomic_write_len`, take the active reference, and invoke `ops->write()`. mmap wraps provider `vm_ops` so faults, page-mkwrite, access, and open callbacks all reacquire kernfs active protection.

## Dependencies
The implementation depends on kernfs internal lifetime helpers from `kernfs-internal.h`, VFS file and seq-file APIs, RCU, wait queues, poll masks, workqueues, fsnotify, page cache helpers, and global hashed open-file mutexes initialized in `mount.c`.

## Integration Points
`kernfs_init_inode()` installs `kernfs_file_fops` for `KERNFS_FILE` nodes. kernfs users create files through `__kernfs_create_file()` and provide `struct kernfs_ops` callbacks. `kernfs_notify()` integrates with both poll/select users via the open node wait queue and fsnotify users through a deferred work item that walks mounted superblocks. Directory removal/deactivation code uses `kernfs_should_drain_open_files()` and `kernfs_drain_open_files()` to unmap and release outstanding opens.

## Risks
The active-reference contract is strict: most provider callbacks are only valid while `kernfs_get_active()` succeeds. The seq iteration path has special handling for `ERR_PTR(-ENODEV)` to avoid double-dropping active references. mmap is intentionally conservative: it rejects changing `vm_ops` across mappings and provider close callbacks because kernfs cannot wrap close safely. `kernfs_notify()` may be called from any context, so its singly linked pending list and reference handling must remain race-free.

## Test/Build Signals
Build coverage requires kernfs, seq_file, fsnotify, poll, and mmap APIs. Useful runtime signals include successful sysfs/cgroup attribute reads and writes, poll wakeups after `kernfs_notify()`, fsnotify modify events, correct `-ENODEV` behavior during node removal, and no leaked release callbacks or mmap mappings after draining.
