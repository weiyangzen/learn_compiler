# Research: sources/linux/ipc/syscall.c

## Purpose
`syscall.c` implements the legacy `sys_ipc()` multiplexer for architectures that still request it, plus old compat multiplexing for selected compat architectures. It demultiplexes a packed IPC call number into System V semaphore, message queue, and shared-memory kernel entry points.

## Important APIs/Data Structures
The native path is `ksys_ipc()` behind `__ARCH_WANT_SYS_IPC`, exposed by `SYSCALL_DEFINE6(ipc, ...)`. The compat path is `compat_ksys_ipc()` behind `CONFIG_COMPAT` and `CONFIG_ARCH_WANT_OLD_COMPAT_IPC`, exposed by `COMPAT_SYSCALL_DEFINE6(ipc, ...)`. Small ABI helper structs are `struct ipc_kludge` from headers and local `struct compat_ipc_kludge` for old `MSGRCV` argument packing.

## Control Flow
The dispatcher extracts a historical version from the high 16 bits of `call`, masks the low 16-bit command, and switches over IPC operations. Semaphore commands call `ksys_semtimedop()`, `compat_ksys_semtimedop()`, `ksys_semget()`, and old `semctl` wrappers. Message commands call `ksys_msgsnd()`, `ksys_msgrcv()`, `ksys_msgget()`, and old `msgctl` wrappers, with special handling for version-0 `MSGRCV` kludge structs. Shared-memory commands call `do_shmat()` plus `put_user()` of the mapped address, `ksys_shmdt()`, `ksys_shmget()`, and old `shmctl` wrappers. Unknown commands return `-ENOSYS`.

## Dependencies
The file depends on architecture configuration symbols, SysV IPC `ksys_*` functions from `sem.c`, `msg.c`, and `shm.c`, old IPC version parsing wrappers declared through `util.h`, user-copy helpers, compat pointer conversion, and time32 compatibility for old timed semaphore operations.

## Integration Points
Architectures that do not wire individual SysV IPC syscalls can expose one `ipc` syscall and rely on this dispatcher. It is also a compatibility shim for old userspace ABIs that pass message receive arguments through a packed structure or return `shmat` addresses through a user pointer instead of the normal return register.

## Risks
This file is ABI-sensitive: argument positions differ per subcommand, and historical version handling must remain intact. `SHMAT` writes the mapped address through `third` and must propagate mapping errors before `put_user()`. The native `SEMTIMEDOP` path depends on 64-bit or time32 configuration, returning `-ENOSYS` otherwise. Bad pointer checks must preserve old `-EINVAL` versus `-EFAULT` behavior.

## Test/Build Signals
Build signals require architecture configs `__ARCH_WANT_SYS_IPC` and/or `CONFIG_ARCH_WANT_OLD_COMPAT_IPC`. Runtime tests should exercise each demuxed command through the legacy `ipc` syscall, including version-0 and default `MSGRCV`, native and compat `SHMAT` address returns, `SEMTIMEDOP` with and without supported time ABI, null pointer validation for `SEMCTL` and old `MSGRCV`, and unknown command `-ENOSYS`.
