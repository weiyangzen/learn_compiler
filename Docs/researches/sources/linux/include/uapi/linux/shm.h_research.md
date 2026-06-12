# Research: sources/linux/include/uapi/linux/shm.h

## Purpose
`shm.h` defines the System V shared memory userspace ABI, including limits, creation/attach flags, control commands, descriptor layouts, and hugepage encodings.

## Important APIs/Data Structures
`struct shmid_ds` contains IPC permissions, segment size, process IDs, attach counts, and timestamps. `struct shm_info` reports system-wide shared memory accounting. Constants define `SHMMIN`, `SHMMNI`, `SHMMAX`, `SHMALL`, `SHMSEG`, access mode bits, creation flags such as `SHM_HUGETLB` and `SHM_NORESERVE`, hugepage size encodings, attach flags `SHM_RDONLY`, `SHM_RND`, `SHM_REMAP`, `SHM_EXEC`, and commands `SHM_LOCK`, `SHM_UNLOCK`, `SHM_STAT`, `SHM_INFO`, and `SHM_STAT_ANY`.

## Control Flow
Userspace creates segments with `shmget`, attaches them with `shmat`, controls them with `shmctl`, and detaches with `shmdt`. The kernel enforces permissions and namespace limits, maps memory into process address spaces, and handles deletion after the final detach when marked for removal.

## Dependencies
The header depends on `linux/ipc.h`, `linux/errno.h`, generic hugetlb flag encodings, and architecture-specific `asm/shmbuf.h`.

## Integration Points
Integration points include SysV IPC kernel code, IPC namespaces, database/shared-cache applications, hugepage allocation paths, libc wrappers, and checkpoint/restore tools.

## Risks
Large limit macros use `ULONG_MAX` and can overflow careless userspace arithmetic. Hugepage flag encodings must match hugetlb definitions. Attach flags can remap or permit execution, so permission and address validation are security-sensitive. Compat layouts differ by architecture.

## Test/Build Signals
Signals include SysV shared memory selftests, namespace isolation tests, hugepage segment tests, lock/unlock permission checks, attach/detach lifecycle tests, and 32/64-bit layout checks.

