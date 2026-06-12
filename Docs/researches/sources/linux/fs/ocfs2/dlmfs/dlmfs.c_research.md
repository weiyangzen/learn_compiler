# Research: sources/linux/fs/ocfs2/dlmfs/dlmfs.c

## Purpose

`dlmfs.c` implements the VFS-facing `ocfs2_dlmfs` pseudo-filesystem that exposes a minimal userspace interface to the OCFS2 DLM. Userspace creates a top-level directory for a DLM domain, creates regular files as lock names inside that domain, opens those files to acquire PR or EX locks, reads/writes the lock value block, polls for blocking AST state, and closes/unlinks files to release or destroy locks.

## Important APIs/Data Structures

- Filesystem registration: `dlmfs_fs_type`, `init_dlmfs_fs()`, `exit_dlmfs_fs()`, `dlmfs_init_fs_context()`, `dlmfs_get_tree()`, and `dlmfs_fill_super()`.
- VFS operations: `dlmfs_file_operations`, `dlmfs_dir_inode_operations`, `dlmfs_root_inode_operations`, `dlmfs_ops`, and `dlmfs_file_inode_operations`.
- File lock lifecycle: `dlmfs_file_open()` maps open flags to DLM lock level, calls `user_dlm_cluster_lock()`, and stores `struct dlmfs_filp_private`; `dlmfs_file_release()` calls `user_dlm_cluster_unlock()`.
- Namespace operations: `dlmfs_mkdir()` registers a DLM domain, `dlmfs_create()` creates lock files, and `dlmfs_unlink()` destroys a lockres before removing the dentry.
- LVB access: `dlmfs_file_read()` calls `user_dlm_read_lvb()` and `dlmfs_file_write()` calls `user_dlm_write_lvb()`.
- Module ABI capability string: read-only `capabilities` module parameter returns `"bast stackglue"`.

## Control Flow

Module initialization creates a slab cache for `struct dlmfs_inode_private`, allocates the global `user_dlm_worker` workqueue, sets the user-DLM locking protocol version, and registers `ocfs2_dlmfs`. Mounting calls `dlmfs_fill_super()`, which creates a nodev superblock and root directory inode.

At the root, `mkdir` is restricted to domain creation. `dlmfs_mkdir()` validates the domain name, allocates a directory inode, calls `user_dlm_register()` to connect to the cluster domain, stores the returned `struct ocfs2_cluster_connection`, and persists the dentry. Inside a domain directory, `create` validates the lock name, rejects names beginning with `$`, allocates a regular-file inode, initializes its `user_lock_res`, and pins the parent directory inode so lock destruction precedes domain unregister on teardown.

Opening a regular file decodes `O_RDONLY` as PR and `O_WRONLY`/`O_RDWR` as EX; `O_NONBLOCK` becomes `DLM_LKF_NOQUEUE`. It acquires the cluster lock through `user_dlm_cluster_lock()`, translating noqueue `-EAGAIN` to `-ETXTBSY` for userspace. Closing decrements the matching holder count through `user_dlm_cluster_unlock()`.

Reads return the current LVB only if `user_dlm_read_lvb()` reports it valid. Writes copy at most `DLM_LVB_LEN` bytes from userspace and require the underlying user-DLM lock to be held at EX level. `poll()` waits on the lockres event queue and reports readable state when `USER_LOCK_BLOCKED` is set by a BAST.

Eviction unregisters domain directories and destroys regular-file lock resources unless teardown is already in progress. Module exit unregisters the filesystem, destroys the workqueue, waits for delayed inode RCU frees with `rcu_barrier()`, and destroys the inode cache.

## Dependencies

- Kernel VFS and memory APIs: superblocks, inodes, dentries, fs contexts, simple directory helpers, file operations, module parameters, slab caches, workqueues, poll, user copy, and inode lifecycle helpers.
- `userdlm.h` provides `struct dlmfs_inode_private`, `struct dlmfs_filp_private`, `DLMFS_I()`, `DLMFS_MAGIC`, `user_dlm_worker`, and the user-DLM lock helpers.
- OCFS2 stack glue supplies cluster connection and DLM lock-level constants.

## Integration Points

- Forms the user-visible ABI for `userdlm.c`; VFS open/close/read/write/poll calls are translated into cluster lock operations and LVB access.
- Shares `user_dlm_worker` with `userdlm.c`, allocating it during module init and destroying it during module exit.
- Connects domains via `user_dlm_register()` and disconnects them via `user_dlm_unregister()` when directory inodes are evicted.
- The read-only `capabilities` parameter lets userspace detect BAST polling and stackglue support independent of mount state.

## Risks

- VFS lifetime ordering is critical. Regular lock files hold a parent inode reference so their locks are torn down before the domain connection is unregistered; breaking that ordering can leave lock operations with a dead connection.
- `dlmfs_file_write()` writes only the copied byte count into the LVB helper without passing the file offset, so writes are effectively from the start of the LVB buffer in this source shape.
- `poll()` exposes only blocking state, not general readability; userspace must understand that `EPOLLIN` means a BAST is pending.
- Open flag interpretation is intentionally small. `O_RDWR` maps to EX and `O_APPEND` is stripped because append semantics do not make sense for fixed-size LVBs.
- Destroy/unlink can return `-EBUSY` from `user_dlm_destroy_lock()` when holders remain; userspace and VFS callers must tolerate that.

## Test/Build Signals

- Build checks require `CONFIG_OCFS2_FS` and successful linking with `userdlm.o` into `ocfs2_dlmfs.o`.
- Mount tests should verify root creation, domain `mkdir`, invalid long domain rejection, lock-file creation, rejection of `$`-prefixed names, and persistent dentries.
- Lock ABI tests should verify PR acquisition through read-only open, EX through write/read-write open, noqueue failure translation to `-ETXTBSY`, close release, unlink busy behavior, and teardown on inode eviction.
- LVB and poll tests should cover read validity, EX-only write enforcement through `userdlm.c`, fixed `DLM_LVB_LEN` size, partial writes near EOF, and BAST-triggered `EPOLLIN`.
