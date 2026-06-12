# Research: sources/linux/kernel/signal.c

## Purpose

This file implements core Linux signal generation, queuing, permission checks, delivery, job control, ptrace stops, signal masks, signal-related syscalls, `siginfo` conversion, alternate signal stacks, and signal subsystem initialization.

## Important APIs and Data Structures

- `sigqueue_cachep` allocates `struct sigqueue` records for queued signal metadata.
- Pending state is represented by `struct sigpending` bitmaps and lists on both `task_struct::pending` and `signal_struct::shared_pending`.
- `struct sighand_struct` stores per-signal `k_sigaction` handlers protected by `siglock`.
- Job-control state uses `task_struct::jobctl` bits such as `JOBCTL_STOP_PENDING`, `JOBCTL_TRAP_STOP`, `JOBCTL_TRAPPING`, and `JOBCTL_TRAP_FREEZE`.
- Delivery APIs include `recalc_sigpending()`, `dequeue_signal()`, `signal_wake_up_state()`, `get_signal()`, `signal_setup_done()`, and `exit_signals()`.
- Send APIs include `send_sig_info()`, `send_sig()`, `force_sig()`, `force_fatal_sig()`, `force_exit_sig()`, `force_sig_fault()`, `force_sig_seccomp()`, `kill_pid()`, `kill_pgrp()`, and PID/syscall-specific helpers.
- User-facing syscalls include `kill`, `pidfd_send_signal`, `tgkill`, `tkill`, `rt_sigqueueinfo`, `rt_tgsigqueueinfo`, `rt_sigprocmask`, `rt_sigpending`, `rt_sigtimedwait`, `rt_sigaction`, `sigaltstack`, legacy signal syscalls, `pause`, and `sigsuspend`.

## Control Flow

Signal generation starts with a caller building `kernel_siginfo_t` or using special markers like `SEND_SIG_PRIV`. Permission paths such as `check_kill_permission()` validate signal numbers, audit, credentials, namespace/capability rules, and LSM policy. The send path locks the target sighand and calls `send_signal_locked()`, which normalizes namespace-sensitive pid/uid fields and delegates to `__send_signal_locked()`.

`__send_signal_locked()` first runs `prepare_signal()`, which handles immediate stop/continue side effects such as flushing opposite signals, clearing job-control stop state, and queuing parent notifications. It chooses private or shared pending queues based on `enum pid_type`, avoids duplicate legacy non-RT signals, allocates `sigqueue` metadata when needed, updates signalfd state, sets pending signal bits, handles delayed multiprocess signals during fork, and calls `complete_signal()` to pick and wake a target thread.

Delivery is centered on `get_signal()`. It runs pending task work, handles freezer and cgroup state, reports stop/continue notifications, processes group-exit and job-control traps, prioritizes synchronous faults, dequeues private or shared signals, lets ptrace inspect or rewrite deliverable signals, applies ignored/default/custom action semantics, initiates group stops, performs core-dump fatal handling, and returns a populated `struct ksignal` for architecture-specific frame setup. After a signal frame is installed, `signal_setup_done()` updates blocked masks through `signal_delivered()` or forces `SIGSEGV` if setup failed.

Signal mask syscalls modify `current->blocked` through `set_current_blocked()` or `sigprocmask()`, which retarget shared pending signals before blocking them. Waiting syscalls such as `rt_sigtimedwait` temporarily adjust blocking state, sleep with a high-resolution timeout, restore masks, and dequeue matching signals. Action syscalls route through `do_sigaction()`, which validates immutable/kernel-only signals, filters unsupported flags, flushes now-ignored pending signals, and restores ignored POSIX timer signals when a handler becomes active.

## Dependencies

The file depends on scheduler task states, cgroups/freezer, ptrace, pid namespaces, credentials and user namespaces, LSM hooks, audit, signalfd, POSIX timers, coredump, proc connector, uaccess helpers, syscall register helpers, compat ABI conversion, pidfd helpers, wait queues, task work, sysctl, and architecture hooks for signal frame behavior and address tag handling.

## Integration Points

Architecture signal code calls `get_signal()` and `signal_setup_done()` while building user signal frames. Exit paths call `exit_signals()` and parent notification helpers. Seccomp uses `force_sig_seccomp()` for `SIGSYS`. POSIX timers use preallocated `sigqueue` objects through `posixtimer_send_sigqueue()`. Ptrace uses `ptrace_stop()`, `ptrace_notify()`, and signal rewriting in `ptrace_signal()`. User space reaches this file through signal syscalls, pidfds, legacy APIs, and `sigaltstack`. Kernel subsystems use exported helpers to force or send faults, machine-check errors, perf traps, and process-directed signals.

## Risks

The file is heavily concurrency-sensitive. Most state transitions require `sighand->siglock`, and some also require `tasklist_lock`, RCU, or `cred_guard_mutex` in callers. Bugs can cause missed signals, duplicate legacy signals, lost `siginfo`, incorrect wakeups, unreaped children, ptrace stop races, or invalid group-stop notifications. Signal masks must never allow `SIGKILL` or `SIGSTOP` to be blocked through user APIs. Compat `siginfo` layout conversions are ABI-sensitive. Fatal-signal and coredump paths must coordinate group exit so only one thread drives process death.

## Test and Build Signals

Build signals include compile coverage across compat, legacy syscall, POSIX timer, pidfd, sysctl, and architecture-specific signal-frame options. Runtime signals include signal selftests for mask changes, realtime queue overflow, pidfd delivery scope, ptrace stop/continue behavior, seccomp `SIGSYS`, timer signal delivery, `sigaltstack`, coredumps, `SIGCHLD` autoreap behavior, and stress tests around multithreaded signal delivery and group stops. `siginfo_buildtime_checks()` provides compile-time ABI offset checks.
