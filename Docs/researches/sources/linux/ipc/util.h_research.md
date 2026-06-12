# Research: sources/linux/ipc/util.h

## Purpose

`ipc/util.h` declares the shared System V IPC utility contract used by IPC implementations. It defines IPC ID layout constants, common creation parameters, callback interfaces, object locking helpers, namespace hooks, compatibility structures, and prototypes for permission, lookup, conversion, and RCU lifetime management.

## Important APIs and Data Structures

- IPC ID layout macros define index/sequence packing for normal and extended IPCMNI modes: `IPCMNI_SHIFT`, `IPCMNI_EXTEND_SHIFT`, `IPCMNI`, `IPCMNI_EXTEND`, `IPCMNI_IDX_MASK`, `ipcid_to_idx()`, `ipcid_to_seqx()`, and `ipcid_seq_max()`.
- `struct ipc_params` carries common `key`, flags, and object-specific creation size/count data.
- `struct ipc_ops` abstracts creation, association/security, and optional extra checks for `msgget`, `semget`, and `shmget`.
- `IPC_SEM_IDS`, `IPC_MSG_IDS`, and `IPC_SHM_IDS` index per-namespace `ipc_ids` arrays.
- `ipc_lock_object()`, `ipc_unlock_object()`, `ipc_assert_locked_object()`, `ipc_unlock()`, and `ipc_valid_object()` encode common object lock/RCU conventions.
- API declarations include `ipc_addid()`, `ipc_rmid()`, `ipc_set_key_private()`, `ipcperms()`, `ipcget()`, `free_ipcs()`, `ipc_obtain_object_idr()`, `ipc_obtain_object_check()`, and `ipcctl_obtain_check()`.
- Permission conversion helpers bridge `kern_ipc_perm`, `ipc64_perm`, old `ipc_perm`, and compat structures.

## Control Flow

The header does not implement the full IPC flow, but it defines the sequence that implementation files follow: initialize per-namespace ID tables, create objects through `ipcget()` and `ipc_ops`, lock returned `kern_ipc_perm` objects before mutating them, verify sequence numbers with `ipc_checkid()` when decoding user-visible IDs, and release RCU-held locks with `ipc_unlock()`. It also provides no-op namespace/proc/mqueue stubs when corresponding features are disabled.

## Dependencies

The header depends on IPC namespace types, pid namespace types, kernel UID/GID types through included IPC headers, RCU-managed `kern_ipc_perm`, and compatibility ABI types under `CONFIG_COMPAT`. Sysctl-controlled IPCMNI variables are declared when `CONFIG_SYSVIPC_SYSCTL` is enabled.

## Integration Points

IPC subsystem source files include this header to share the ID and locking rules. Namespace lifecycle code calls the `sem/msg/shm_init_ns()` and exit hooks. Procfs registration uses `ipc_init_proc_interface()` and `ipc_seq_pid_ns()`. Compat syscall wrappers use the compat declarations. `ipc_update_pid()` integrates with kernel pid reference management.

## Risks

The ID packing macros must match the implementation in `ipc_idr_alloc()` and any userspace ABI expectations. Misusing the inline locking helpers can leave RCU sections open or operate on deleted objects. The `ipc_get_maxidx()` cached-index behavior assumes callers hold the appropriate `ids->rwsem` lock and that `ids->max_idx` is maintained correctly by add/remove paths.

## Test and Build Signals

Build signals include successful compilation across `CONFIG_SYSVIPC`, `CONFIG_SYSVIPC_SYSCTL`, `CONFIG_PROC_FS`, `CONFIG_POSIX_MQUEUE`, `CONFIG_COMPAT`, and architecture IPC parse-version combinations. Runtime signals include stable IPC ID reuse semantics, correct compatibility syscall behavior, and lockdep/RCU clean operation under IPC object churn.
