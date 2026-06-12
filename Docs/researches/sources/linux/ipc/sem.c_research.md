# Research: sources/linux/ipc/sem.c

## Purpose
`sem.c` implements System V semaphores: `semget`, `semctl`, `semop`, `semtimedop`, SEM_UNDO handling, namespace lifecycle, and `/proc/sysvipc/sem` reporting. It provides FIFO-compatible blocking behavior, scalable locking for simple operations, complex multi-operation transactions, undo adjustment on task exit, and runtime limits through namespace fields.

## Important APIs/Data Structures
`struct sem_array` is the IPC object for a semaphore set, embedding `kern_ipc_perm`, timestamps, global pending queues, undo list, set size, complex-operation count, and a flexible array of `struct sem`. Each `struct sem` stores value, last modifier pid, per-semaphore lock, per-semaphore pending queues, and replicated operation time. `struct sem_queue` represents one blocked `semop` request. `struct sem_undo` and `struct sem_undo_list` track SEM_UNDO adjustments per task or CLONE_SYSVSEM group.

Important entry points include `ksys_semget()`, `ksys_semctl()`, `ksys_semtimedop()`, `__do_semtimedop()`, `copy_semundo()`, `exit_sem()`, `sem_init_ns()`, and `sem_exit_ns()`.

## Control Flow
`semget` uses generic `ipcget()` and `newary()` to allocate sets within namespace limits. `semctl` dispatches info/stat/get/set/remove commands; `SETVAL` and `SETALL` reset undo adjustments and wake waiters; `IPC_RMID` calls `freeary()` to remove the id, invalidate undo structures, and wake blocked tasks with `-EIDRM`.

`semtimedop` copies operations from userspace, validates count and semaphore numbers, allocates undo state if needed, locks either one semaphore or the full set, then attempts `perform_atomic_semop()`. Successful altering operations update wait queues through `do_smart_update()`. Blocking operations are linked onto per-semaphore or global pending queues, sleep with optional timeout, and are completed by the waker through `update_queue()` and `wake_up_sem_queue_prepare()`.

## Dependencies
The implementation depends on generic IPC id/permission helpers, IPC namespace fields, LSM and audit hooks, RCU, wake queues, spinlocks, rwsems, nospec masking, compat conversion helpers, user-copy helpers, proc seq output, and rhashtable/idr cleanup.

## Integration Points
`ipc_sysctl.c` exposes and validates semaphore limits in `ns->sem_ctls`. `namespace.c` calls `sem_init_ns()` and `sem_exit_ns()`. The old `sys_ipc` multiplexer calls `ksys_semget()`, `ksys_old_semctl()`, and `ksys_semtimedop()`. Process fork/exit paths call `copy_semundo()` and `exit_sem()`. `/proc/sysvipc/sem` is registered by `sem_init()`.

## Risks
The locking model is the main complexity: simple single-semaphore operations can use per-semaphore locks only when no complex operations are active, while complex operations force global mode. Memory ordering for `use_global_lock` and `queue.status` is explicitly paired with release/acquire barriers. SEM_UNDO lifetime races with IPC_RMID and id reuse are handled by RCU and `semid == -1`; mistakes here can corrupt new semaphore sets. Wake queue scanning can be O(N^2) in worst cases.

## Test/Build Signals
Build coverage requires `CONFIG_SYSVIPC`; compat and time32 add alternate syscall paths. Runtime tests should cover `semget` limits, `GET/SETVAL`, `GET/SETALL`, `GETNCNT/GETZCNT`, `IPC_RMID` with sleepers, multi-operation atomicity, blocking decrement and wait-for-zero operations, timeout and signal interruption, SEM_UNDO across exit and CLONE_SYSVSEM, namespace limits, and `/proc/sysvipc/sem` output.
