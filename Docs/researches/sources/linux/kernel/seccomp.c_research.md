# Research: sources/linux/kernel/seccomp.c

## Purpose

This file implements Linux secure computing modes. Strict mode permits only a tiny fixed syscall set, while filter mode evaluates classic BPF seccomp programs on every syscall, supports thread synchronization, optional action caching, audit logging, user notifications, listener file descriptors, and checkpoint/restore inspection hooks.

## Important APIs and Data Structures

- `SECCOMP_MODE_DEAD` is an internal terminal state used after kill actions.
- `struct seccomp_filter` stores reference counts, user counts, logging behavior, notification settings, an action cache, a previous filter pointer, BPF program, notification state, notify lock, and poll wait queue.
- `struct action_cache` stores per-architecture bitmaps for syscalls that are known to always allow.
- `struct notification`, `struct seccomp_knotif`, and `struct seccomp_kaddfd` implement user notification request state and file-descriptor injection.
- Setup and lifetime APIs include `seccomp_prepare_filter()`, `seccomp_prepare_user_filter()`, `seccomp_attach_filter()`, `seccomp_filter_release()`, `get_seccomp_filter()`, and internal refcount helpers.
- Syscall/prctl entry points include `SYSCALL_DEFINE3(seccomp)`, `prctl_set_seccomp()`, and `prctl_get_seccomp()`.
- Runtime enforcement uses `__secure_computing()`, `__secure_computing_strict()`, `seccomp_run_filters()`, and `__seccomp_filter()`.

## Control Flow

Strict mode setup enters through `do_seccomp(SECCOMP_SET_MODE_STRICT)` or `prctl_set_seccomp(SECCOMP_MODE_STRICT)`. `seccomp_set_mode_strict()` checks that the task can still assign the requested mode, disables TSC where applicable, assigns the mode under `sighand->siglock`, and sets syscall work so future syscall entries run seccomp.

Filter setup enters through `seccomp_set_mode_filter()`. It validates flags, copies and validates the user `sock_fprog`, requires either `no_new_privs` or `CAP_SYS_ADMIN`, creates a BPF program with `bpf_prog_create_from_user()`, optionally creates a notification listener, then locks `cred_guard_mutex` for TSYNC and `sighand->siglock` for filter attachment. `seccomp_attach_filter()` enforces the instruction path limit, checks thread synchronization eligibility, links the new filter above the existing tree, prepares action-cache bitmaps, increments the filter count, and optionally syncs the filter to sibling threads.

At syscall time, `__secure_computing()` dispatches by current seccomp mode. Strict mode compares the syscall against `mode1_syscalls` and kills the task for anything else. Filter mode populates `struct seccomp_data`, runs all filters from newest to oldest, and selects the lowest-priority action value. `__seccomp_filter()` then applies the action: set errno and skip, raise `SIGSYS`, notify ptrace, wait for user notification, log and continue, allow, or kill thread/process.

User notification creates a pending `seccomp_knotif`, wakes listener poll waiters, and sleeps until userspace replies, injects file descriptors, or the listener disappears. The listener file supports recv/send/id-valid/set-flags/addfd ioctls and poll. Closing the listener detaches notifications, replies `-ENOSYS` to waiting tasks, and drops the filter reference.

## Dependencies

The file depends on syscall register helpers, BPF classic filter creation and execution, ptrace events, audit, credentials and capabilities, `no_new_privs`, signal delivery (`force_sig_seccomp()`), wait queues and completions, anon inode files, pid/task reference helpers, user-copy helpers, sysctl, and architecture hooks for seccomp filtering and speculation mitigation.

## Integration Points

Syscall entry code calls `__secure_computing()` when `SYSCALL_WORK_SECCOMP` is set. `prctl()` and the `seccomp()` syscall feed setup into `do_seccomp()`. Signal code receives seccomp trap/kill requests through `force_sig_seccomp()`. Ptrace integrates through `PTRACE_EVENT_SECCOMP`. Audit integrates through `audit_seccomp()` and sysctl-controlled action logging. Proc/checkpoint restore can read installed filters and metadata when configured. User notification integrates with poll, ioctls, anon inodes, and fd installation.

## Risks

Security-sensitive risks include failing open if filter pointers are stale, mishandling action priority, allowing unprivileged filters without `no_new_privs`, and incorrect TSYNC ancestor checks. Notification paths have race risk around listener death, interrupted waits, duplicate replies, and addfd lifetime. Action caching must be conservative; only constant allow decisions may remain cached. Memory ordering is important when publishing mode/filter state before setting syscall work and when syncing filters to threads. Logging configuration must reject logging `ALLOW` to prevent excessive audit noise.

## Test and Build Signals

Build signals include configurations with `CONFIG_SECCOMP`, `CONFIG_SECCOMP_FILTER`, compat syscalls, checkpoint/restore, sysctl, and cache debug. Runtime signals include seccomp selftests for strict mode, BPF action ordering, TSYNC failure returns, ptrace trace actions, user notification ioctls including addfd, listener close behavior, audit logging sysctls, and architecture-specific syscall data population. A successful kernel build must also validate BPF instruction rewriting and `BUILD_BUG_ON` checks around notification sizes.
