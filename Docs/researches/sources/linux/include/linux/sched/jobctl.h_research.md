# Research: sources/linux/include/linux/sched/jobctl.h

## Purpose
Defines task job-control bit layout and helper declarations for stop, trace, freezer, and ptrace state coordination.

## Important APIs/Data Structures
Defines `JOBCTL_*` bit numbers and masks including stop pending/dequeued/consume, trap stop/notify/freeze, trapping/listening, ptrace frozen, stopped, and traced states. Exports `task_set_jobctl_pending()`, `task_clear_jobctl_trapping()`, and `task_clear_jobctl_pending()`.

## Control Flow
Signal and ptrace paths set pending job-control bits in `task->jobctl`; stop and trace handling consumes or clears them while updating task states. Masks split signal-number storage, pending trap bits, and terminal stopped/traced state bits.

## Dependencies
Includes `linux/types.h` and forward-declares `task_struct`; used with `task->jobctl` in `linux/sched.h` and signal handling.

## Integration Points
Integrated with group stop, ptrace stop, cgroup freezer traps, signal wakeups, and task state reporting through `task_is_stopped()`/`task_is_traced()`.

## Risks
Job-control bits are siglock-sensitive in users. Incorrect masks can leave a task permanently stopped/traced or lose ptrace notifications. The low 16 bits are reserved for the stop signal number.

## Test/Build Signals
Build with signal and ptrace users. Runtime signals include job-control shell tests, ptrace stop/resume tests, cgroup freezer behavior, and signal wakeup state checks.
