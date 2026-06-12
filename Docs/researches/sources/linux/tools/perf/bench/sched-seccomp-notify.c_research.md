# Research: sources/linux/tools/perf/bench/sched-seccomp-notify.c

## Purpose

This file implements `perf bench sched seccomp-notify`, a scheduler benchmark for seccomp user-notification latency. It repeatedly intercepts a child process's `gettid` syscall through a seccomp notification listener and measures how long the notification receive/send path takes.

## Important APIs and Data Structures

The main globals are `loops` and `sync_mode`. Options are `--loop` and `--sync-mode`. `seccomp()` is a thin wrapper around `syscall(__NR_seccomp)`. `user_notif_syscall()` constructs a classic BPF filter that returns `SECCOMP_RET_USER_NOTIF` for one syscall number and `SECCOMP_RET_ALLOW` for all others, then installs it with `SECCOMP_FILTER_FLAG_NEW_LISTENER`.

`user_notification_sync_loop()` uses `struct seccomp_notif` and `struct seccomp_notif_resp` with `SECCOMP_IOCTL_NOTIF_RECV` and `SECCOMP_IOCTL_NOTIF_SEND`. `USER_NOTIF_MAGIC` is the synthetic return value sent back to the child for intercepted `gettid` calls.

## Control Flow

`bench_sched_seccomp_notify()` parses options, starts timing, enables `PR_SET_NO_NEW_PRIVS`, installs a seccomp filter for `__NR_gettid`, and forks. The child sets a parent-death signal and repeatedly calls `gettid` until it receives a value other than `USER_NOTIF_MAGIC`.

The parent optionally enables `SECCOMP_USER_NOTIF_FD_SYNC_WAKE_UP`, then handles exactly `loops` notifications. Each notification is validated as `__NR_gettid`, answered with success and `USER_NOTIF_MAGIC`, and counted. After the loop, the parent kills the child, validates that it died from `SIGKILL`, computes elapsed time, and prints default or simple benchmark output.

## Dependencies

The code depends on seccomp user notification UAPI headers, classic BPF filter macros, `prctl()`, `ioctl()`, fork/wait, Linux time constants, and perf bench formatting globals. It provides local definitions for `SECCOMP_USER_NOTIF_FD_SYNC_WAKE_UP` and `SECCOMP_IOCTL_NOTIF_SET_FLAGS` when headers are older.

## Integration Points

The exported `bench_sched_seccomp_notify()` entry is registered in `builtin-bench.c` as `sched/seccomp-notify`. The benchmark uses global `bench_format` from the perf bench dispatcher. It integrates directly with the kernel seccomp notification ABI rather than perf event collection.

## Risks

This benchmark requires kernel support for seccomp user notifications and permission to install the filter. Most failures call `err()` or `errx()` and terminate the process. The usage string contains a spelling typo in `secccomp-notify`, though the registered benchmark name is `seccomp-notify`. Timing includes setup and fork overhead because the timer starts before filter creation.

## Test and Build Signals

Build success depends on seccomp UAPI declarations and BPF filter macros. Runtime checks include `perf bench sched seccomp-notify`, `perf bench sched seccomp-notify --loop 1000`, and, on kernels supporting the flag, `perf bench sched seccomp-notify --sync-mode`. Expected default output reports executed system calls, total time, usec/op, and ops/sec.
