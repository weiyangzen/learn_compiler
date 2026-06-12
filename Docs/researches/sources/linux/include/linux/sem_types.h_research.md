# Research: sources/linux/include/linux/sem_types.h

## Purpose
This header defines the small per-task SysV semaphore state container used by scheduler/task structures without including the full semaphore implementation.

## Important APIs/Data Structures
It forward declares `struct sem_undo_list`. `struct sysv_sem` contains `struct sem_undo_list *undo_list` when `CONFIG_SYSVIPC` is enabled, and is otherwise empty.

## Control Flow
There is no executable control flow. The `undo_list` pointer is populated, copied, or released by SysV semaphore lifecycle code declared in `sem.h`.

## Dependencies
The header has no direct includes and is controlled by `CONFIG_SYSVIPC`.

## Integration Points
It integrates task structures with SysV IPC semaphore undo tracking while keeping most semaphore internals opaque.

## Risks
The empty-struct fallback keeps embedding code buildable, but any real semaphore undo behavior is absent without SysV IPC. Pointer lifetime is owned by IPC code and must not be manipulated directly by generic task code.

## Test/Build Signals
Build signals are enabled and disabled SysV IPC configurations. Runtime signals are indirect through semaphore undo behavior in process lifecycle tests.
