# Research: sources/linux/ipc/compat.c

## Purpose
`compat.c` provides shared 32-bit compatibility conversions for System V IPC permission structures. It normalizes legacy or compat userspace layouts into kernel `ipc64_perm` data and formats kernel permissions back into compat layouts for compat syscalls in `msg.c`, `sem.c`, and `shm.c`.

## Important APIs/Data Structures
The exported helpers are `get_compat_ipc64_perm()`, `get_compat_ipc_perm()`, `to_compat_ipc64_perm()`, and `to_compat_ipc_perm()`. Inputs and outputs include `struct compat_ipc64_perm`, `struct compat_ipc_perm`, and the native `struct ipc64_perm`. The old-format conversion uses `SET_UID()` and `SET_GID()` to truncate or map kernel uid/gid fields into legacy compat fields.

## Control Flow
The `get_*` helpers copy a compat permission structure from userspace into a local temporary and then copy only writable fields used by IPC_SET-style commands: uid, gid, and mode. The `to_*` helpers fill stack/local compat structures from native kernel IPC permissions for IPC_STAT-style commands. `to_compat_ipc64_perm()` preserves key, uid/gid, creator ids, mode, and sequence in the modern compat layout; `to_compat_ipc_perm()` writes the older compact form.

## Dependencies
The file depends on compat type definitions, user-access helpers, IPC permission structures, highuid conversion macros, and `util.h` declarations. It is compiled when `CONFIG_SYSVIPC_COMPAT` is enabled and is consumed by compat code in the SysV message, semaphore, and shared-memory implementations.

## Integration Points
`msg.c` calls these helpers in compat `msgctl` conversions. `sem.c` calls them for compat `semctl`. `shm.c` calls them for compat `shmctl`. This centralizes permission conversion so each IPC subsystem only handles its object-specific fields and time/size layout differences.

## Risks
The helpers intentionally copy a limited subset for setters; adding more fields could let compat userspace modify kernel-maintained permission metadata. The older `compat_ipc_perm` path has uid/gid width constraints, so truncation behavior must remain compatible with historical ABI expectations. All functions must preserve `-EFAULT` behavior on failed userspace copies.

## Test/Build Signals
Build coverage requires compat SysV IPC enabled. Runtime signals include successful compat `msgctl(IPC_SET/IPC_STAT)`, `semctl(IPC_SET/IPC_STAT)`, and `shmctl(IPC_SET/IPC_STAT)` on both modern `IPC_64` and old IPC command encodings. Fault-injection or bad-pointer tests should return `-EFAULT`; old-format tests should validate uid/gid mapping behavior.
