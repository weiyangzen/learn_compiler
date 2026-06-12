# Research: sources/linux/include/linux/sem.h

## Purpose
This header exposes the kernel-facing System V semaphore task-lifecycle hooks and includes the shared SysV semaphore uapi and type definitions.

## Important APIs/Data Structures
It includes `uapi/linux/sem.h` and `linux/sem_types.h`. When `CONFIG_SYSVIPC` is enabled, it declares `copy_semundo(u64 clone_flags, struct task_struct *tsk)` and `exit_sem(struct task_struct *tsk)`. Otherwise, both are inline no-op success stubs.

## Control Flow
Fork/clone paths call `copy_semundo()` to copy or share semaphore undo state based on clone flags. Task exit paths call `exit_sem()` to release or apply per-task semaphore undo adjustments. Disabled SysV IPC builds compile these calls away through stubs.

## Dependencies
The file depends on uapi SysV semaphore definitions, `sem_types.h`, and a forward declaration of `struct task_struct`. Behavior is gated by `CONFIG_SYSVIPC`.

## Integration Points
It integrates process lifecycle code with SysV IPC semaphore undo handling.

## Risks
Semaphore undo state must follow clone and exit semantics exactly; otherwise SysV semaphore values can leak or be adjusted incorrectly. Disabled-build stubs return success, so tests must include enabled configurations for real behavior.

## Test/Build Signals
Build signals include clean compilation with and without `CONFIG_SYSVIPC`. Runtime signals include SysV semaphore undo tests across fork, clone, exec, and exit.
