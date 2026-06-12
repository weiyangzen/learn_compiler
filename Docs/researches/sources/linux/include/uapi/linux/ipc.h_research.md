# Research: sources/linux/include/uapi/linux/ipc.h

## Purpose
`ipc.h` defines common System V IPC UAPI pieces shared by semaphore, message queue, and shared-memory operations. It provides permission metadata, command numbers, creation flags, and the multiplexed syscall operation encoding.

## Important APIs/Data Structures
The central structure is `struct ipc_perm`, containing key, UID/GID ownership, creator UID/GID, mode, and sequence number fields. `struct ipc_kludge` supports legacy message receive argument packing. Constants define `IPC_PRIVATE`, creation flags such as `IPC_CREAT`, `IPC_EXCL`, and `IPC_NOWAIT`, control commands such as `IPC_RMID`, `IPC_SET`, `IPC_STAT`, and `IPC_INFO`, version bits `IPC_OLD` and `IPC_64`, and operation numbers for semaphore, message, and shared-memory calls.

## Control Flow
User space creates or looks up an IPC object with a key and flags, then uses type-specific operations to send messages, operate semaphores, or attach shared memory. Control operations address the common `ipc_perm` metadata. `IPCCALL(version, op)` combines an ABI version and operation for older multiplexed syscall paths.

## Dependencies
The header includes `<linux/types.h>` for kernel key and ID types and `<asm/ipcbuf.h>` for architecture-specific IPC buffer details.

## Integration Points
It integrates with `semget`/`semctl`/`semop`, `msgget`/`msgctl`/`msgsnd`/`msgrcv`, `shmget`/`shmctl`/`shmat`/`shmdt`, libc wrappers, and compatibility handling for old versus 64-bit IPC metadata layouts.

## Risks
Permission and sequence fields are ABI-stable and architecture-sensitive. Legacy version handling can cause structure-size mismatches, especially in compat or old userspace. The DIPC flags are historical and should not be treated as evidence of active distributed IPC support.

## Test/Build Signals
Build tests should include this header alongside semaphore, message, and shared-memory headers. Runtime signals include creating IPC objects with expected modes, exercising `IPC_STAT`/`IPC_SET`/`IPC_RMID`, and verifying `IPC_64` command encoding on supported architectures.
