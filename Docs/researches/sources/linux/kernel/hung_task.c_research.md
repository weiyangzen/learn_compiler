# Research: sources/linux/kernel/hung_task.c

## Purpose
Implements `khungtaskd`, the kernel watchdog thread that detects tasks stuck in uninterruptible sleep and reports diagnostics or panics according to sysctl policy.

## Important APIs/data structures
Key tunables are `sysctl_hung_task_timeout_secs`, `sysctl_hung_task_check_interval_secs`, `sysctl_hung_task_warnings`, `sysctl_hung_task_panic`, `sysctl_hung_task_check_count`, `sysctl_hung_task_detect_count`, and `hung_task_si_mask`. Important functions include `task_is_hung()`, `check_hung_uninterruptible_tasks()`, `hung_task_info()`, `reset_hung_task_detector()`, PM notifier `hungtask_pm_notify()`, and watchdog thread `watchdog()`.

## Control flow
The watchdog sleeps until the configured interval expires, unless reset or suspended. It scans process threads under RCU, periodically dropping the RCU read lock to avoid long grace-period stalls. A task is considered hung when it remains `TASK_UNINTERRUPTIBLE`, not killable/idle/frozen, and its context-switch count has not advanced past the timeout. Reporting prints task state, optional blocker information, system info, all-CPU backtraces, and may panic once the panic threshold is reached.

## Dependencies
Depends on scheduler task state, RCU iteration, sysctl, PM notifier, panic notifier, tracepoint `sched_process_hang`, NMI watchdog touch, optional blocker inspection, and `sys_info()`.

## Integration points
Registered by `subsys_initcall()`. Sysctl entries appear under `kernel.*`; `reset_hung_task_detector()` is exported for other kernel code. Suspend/hibernate notifications suppress checks during low-power transitions.

## Risks
False positives are possible for long but legitimate D-state waits. The scan must limit RCU hold time and task references carefully. Panic behavior is configurable and high impact. Blocker diagnostics depend on optional lock owner tracking being accurate.

## Test/build signals
Signals include khungtaskd creation, sysctl registration, controlled hung-task warning output, writable detect-count reset only to zero, PM suspend suppression, and optional blocker/backtrace output under configured builds.
