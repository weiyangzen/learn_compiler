# Research: sources/linux/ipc/shm.c

## Purpose
`shm.c` implements System V shared memory: `shmget`, `shmctl`, `shmat`, `shmdt`, namespace lifecycle, orphan cleanup, VMA/file wrappers, and `/proc/sysvipc/shm` reporting. It backs segments with tmpfs or hugetlb files while preserving SysV IPC permissions, ids, attach counts, timestamps, and destruction semantics.

## Important APIs/Data Structures
`struct shmid_kernel` is the private kernel segment object, embedding `kern_ipc_perm`, the backing file, attach count, size, timestamps, creator/last-operation pids, mlock accounting, creator task, creator list node, and namespace pointer. `struct shm_file_data` is attached to wrapper files and records the IPC id, namespace, real backing file, and original vm operations. Important entry points include `ksys_shmget()`, `ksys_shmctl()`, `do_shmat()`, `ksys_shmdt()`, `exit_shm()`, `shm_destroy_orphaned()`, `shm_init_ns()`, and `shm_exit_ns()`.

## Control Flow
`shmget` delegates to `ipcget()` with `newseg()` as creator. `newseg()` validates size and namespace page limits, allocates `shmid_kernel`, allocates a tmpfs or hugetlb backing file, inserts the IPC id, links the segment to the creator task, and updates namespace total pages. `shmctl` handles info/stat commands, permission updates/removal through `shmctl_down()`, and `SHM_LOCK/UNLOCK` through `shmctl_do_lock()`.

`do_shmat()` validates address flags, checks permissions/security, takes a reference to the backing file, creates a wrapper file with shm file operations, maps it through `do_mmap()`, and then drops the provisional attach reference. VMA open/close hooks increment/decrement real attach counts. `ksys_shmdt()` locates VMAs backed by `shm_vm_ops` at the requested address and unmaps all matching fragments for the same segment.

## Dependencies
The implementation depends on generic IPC helpers, tmpfs/shmem and hugetlb file setup, mmap/VMA APIs, memory policy callbacks, LSM and audit hooks, IPC namespaces, user namespaces, rhashtable/idrs, RCU, task creator lists, ucounts for mlock, and proc seq output.

## Integration Points
`ipc_sysctl.c` exposes `shm_ctlmax`, `shm_ctlall`, `shm_ctlmni`, and `shm_rmid_forced`; enabling forced removal calls `shm_destroy_orphaned()`. `namespace.c` calls `shm_init_ns()` and `shm_exit_ns()`. The old `sys_ipc` multiplexer calls `ksys_shmget()`, `ksys_old_shmctl()`, `do_shmat()`, and `ksys_shmdt()`. Process exit calls `exit_shm()` to unlink or destroy creator-owned segments.

## Risks
Attach/detach lifetime is delicate because wrapper files, backing files, VMAs, and IPC ids can outlive one another. `do_shmat()` compares stored backing file pointers to detect id reuse during later mmap. `SHM_DEST` and `shm_rmid_forced` destruction depends on attach counts and creator-list state. Address rounding/remap behavior must preserve historical ABI semantics. `SHM_LOCK` has capability, owner, and rlimit checks and must release mlock accounting on destroy.

## Test/Build Signals
Build coverage requires `CONFIG_SYSVIPC`; hugetlb, NUMA, compat, and MMU options add paths. Runtime tests should cover tmpfs and hugetlb segments, size/page limit failures, attach/detach counts, `IPC_RMID` before and after detach, `shm_rmid_forced`, `SHM_LOCK/UNLOCK`, `SHM_RDONLY`, `SHM_RND`, `SHM_REMAP`, fragmented detach after `mprotect`/`munmap`, namespace isolation, and `/proc/sysvipc/shm` stats.
