# Research: sources/linux/include/linux/sched/signal.h

## Purpose
Defines task signal-handling structures and scheduler-adjacent signal APIs for shared process signal state, job-control stops, pending signal checks, signal wakeups, alternate stacks, task iteration, and rlimits.

## Important APIs/Data Structures
Key structures are `sighand_struct`, `pacct_struct`, `cpu_itimer`, `task_cputime_atomic`, `thread_group_cputimer`, `multiprocess_signals`, `core_state`, and `signal_struct`. Important APIs/macros include `signal_set_stop_flags()`, `flush_signals()`, `dequeue_signal()`, `kernel_dequeue_signal()`, `kernel_signal_stop()`, force/send/kill signal helpers, `set_notify_signal()`, `restart_syscall()`, `signal_pending*()`, `fault_signal_pending()`, `signal_wake_up()`, restore-sigmask helpers, alternate signal stack helpers, task iteration macros, `task_pid_type()`, `thread_group_leader()`, `same_thread_group()`, `lock_task_sighand()`, and rlimit accessors.

## Control Flow
Signal state is split between `task_struct` pending fields, shared `signal_struct`, and protected `sighand_struct`. Dequeue and kernel stop helpers take `sighand->siglock`, update jobctl/task state, then schedule as needed. Pending-signal helpers combine real signals with `TIF_NOTIFY_SIGNAL`. Fatal wakeups clear stopped/traced jobctl bits before waking target states. Restore-sigmask helpers either use `TIF_RESTORE_SIGMASK` or a task boolean depending on architecture support.

## Dependencies
Includes RCU lists, signal types, scheduler/task/jobctl headers, credentials, pid, posix timers, MM types, and ptrace. Relies on current task, thread flags, wait queues, hrtimers, seqlocks, and PID namespaces.

## Integration Points
Central to signal delivery, ptrace, group exit/stop, coredumps, POSIX CPU timers, process accounting, wait/parent notification, alternate signal stacks, task list walking, and rlimit reads.

## Risks
Most shared signal state requires `sighand->siglock`; lockless reads are limited and documented. Stop/continue flags overlap group-exit semantics. Task iteration macros require proper RCU/tasklist locking by users. Signal stack boundary logic differs by stack growth direction.

## Test/Build Signals
Build with POSIX timers, ptrace, cgroups, BSD accounting, audit, taskstats, and restore-sigmask variants. Runtime signals include signal delivery, job-control, ptrace, coredump, wait4, altstack, and rlimit tests.
