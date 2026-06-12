# Research: sources/linux/fs/ocfs2/dlmfs/userdlm.h

## Purpose

`userdlm.h` defines the shared interface between the dlmfs VFS layer and the user-DLM locking implementation. It provides lock-state flags, the per-lock resource structure, function prototypes for lock/domain/LVB operations, private inode/file structures used by `dlmfs.c`, and the `DLMFS_I()` helper for recovering dlmfs private inode state.

## Important APIs/Data Structures

- Lock flags: `USER_LOCK_ATTACHED`, `USER_LOCK_BUSY`, `USER_LOCK_BLOCKED`, `USER_LOCK_IN_TEARDOWN`, `USER_LOCK_QUEUED`, and `USER_LOCK_IN_CANCEL`.
- `USER_DLM_LOCK_ID_MAX_LEN` limits dlmfs lock names to 32 bytes including the checked boundary used by `dlmfs_create()` and `user_dlm_lock_res_init()`.
- `struct user_lock_res` contains the per-file lock state: spinlock, flags, lock name, current level, PR/EX holder counts, OCFS2 lksb, requested/blocking levels, wait queue, and queued work item.
- Public functions: lock initialization/destruction, cluster lock/unlock, LVB read/write, domain register/unregister, and locking-protocol setup.
- `struct dlmfs_inode_private` embeds `struct user_lock_res`, an OCFS2 cluster connection pointer, a parent inode pointer, and the VFS inode.
- `struct dlmfs_filp_private` records the lock level acquired by one open file description.
- `DLMFS_MAGIC` identifies the pseudo-filesystem superblock.

## Control Flow

This header has no runtime control flow, but it defines the data layout used by the runtime. `dlmfs.c` allocates `struct dlmfs_inode_private` from its slab cache and uses `DLMFS_I()` to access embedded user-DLM state. For regular-file inodes, `ip_lockres` is initialized and later passed into the user-DLM APIs. For directory inodes, `ip_conn` stores the cluster connection registered for the dlmfs domain.

The `struct user_lock_res` fields are the synchronization contract for `userdlm.c`: operations take `l_lock`, update flags and levels, sleep or wake on `l_event`, and use `l_work` on the global `user_dlm_worker` for BAST-driven downconverts.

## Dependencies

- Kernel headers for modules, VFS inode/file types, integer types, workqueues, spinlocks, and wait queues.
- OCFS2 stack-glue types are referenced indirectly through `struct ocfs2_dlm_lksb` and `struct ocfs2_cluster_connection`; the concrete definitions are included by implementation files before use.
- `dlmfs.c` and `userdlm.c` both depend on this header for shared structure layout and prototypes.

## Integration Points

- `DLMFS_I()` is the key bridge from generic `struct inode` to dlmfs-specific state in both VFS and locking code.
- `user_dlm_worker` is declared here and defined/allocated in `dlmfs.c`, then used in `userdlm.c`.
- Function prototypes define the narrow API that `dlmfs.c` uses; callers do not manipulate OCFS2 DLM primitives directly.
- `struct dlmfs_filp_private` lets `dlmfs_file_release()` know which lock level to release for a particular open.

## Risks

- Structure layout is shared across files. Changing `struct dlmfs_inode_private` or `DLMFS_I()` affects inode allocation/free and all lock access paths.
- The lock-name maximum must stay aligned with VFS validation; if callers bypass `dlmfs_create()` checks, `user_dlm_lock_res_init()` relies on `BUG_ON()`.
- Flag meanings are concurrency-sensitive. Reusing a bit or changing a flag without updating wait/queue logic in `userdlm.c` can create permanent waits or unsafe downconverts.
- The header exposes `user_dlm_worker` as a global; initialization and teardown ordering must remain coordinated with queued work and inode lifetime.

## Test/Build Signals

- Build signals include successful compilation of both `dlmfs.c` and `userdlm.c` against this header and correct resolution of `user_dlm_worker`.
- ABI-sensitive tests should verify lock-name length rejection, inode private conversion with `DLMFS_I()`, file-private release level tracking, and `DLMFS_MAGIC` reported through filesystem stat paths.
- Concurrency tests should indirectly validate the flag contract by exercising busy waits, BAST-blocked poll wakeups, cancel state, teardown state, and queued downconvert work.
