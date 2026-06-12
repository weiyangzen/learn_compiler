# Research: sources/linux/include/uapi/linux/sem.h

## Purpose
`sem.h` defines the System V semaphore userspace ABI. It exposes operation flags, `semctl` commands, descriptor layouts, operation records, and system limit constants.

## Important APIs/Data Structures
Key definitions include `SEM_UNDO`, `GETPID`, `GETVAL`, `GETALL`, `GETNCNT`, `GETZCNT`, `SETVAL`, `SETALL`, `SEM_STAT`, `SEM_INFO`, and `SEM_STAT_ANY`. `struct semid_ds` contains IPC permissions and timestamps/counts, `struct sembuf` describes individual `semop` operations, `union semun` is the control argument union, and `struct seminfo` reports system limits. Constants include `SEMMNI`, `SEMMSL`, `SEMMNS`, `SEMOPM`, `SEMVMX`, and undo-related limits.

## Control Flow
Userspace creates semaphore sets with SysV IPC calls, performs arrays of `sembuf` operations through `semop`/`semtimedop`, and queries or changes state with `semctl`. The kernel applies operations atomically when constraints are satisfied or blocks/wakes tasks as semaphore values change.

## Dependencies
The header depends on `linux/ipc.h` and architecture-specific semaphore buffer definitions from `asm/sembuf.h`.

## Integration Points
Integration points include SysV IPC kernel code, libc IPC wrappers, legacy databases, service coordination tools, IPC namespaces, and checkpoint/restore tooling.

## Risks
Semaphore operations can block indefinitely and interact with `SEM_UNDO` process-exit cleanup. ABI layout varies with architecture-specific time and padding fields, so compat handling matters. Large limit constants need validation to avoid overflow in userspace calculations.

## Test/Build Signals
Signals include SysV IPC selftests, `semctl` command coverage, namespace isolation tests, `SEM_UNDO` cleanup tests, timed wait behavior, and 32/64-bit layout checks.

