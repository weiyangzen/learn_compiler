# Research: sources/linux/tools/testing/selftests/seccomp/seccomp_bpf.c

## Purpose
This file is the main seccomp BPF kselftest suite. It validates strict mode, filter installation, BPF return-action semantics, filter precedence, tracing interactions, thread synchronization, user notification, addfd, wait-killable notification behavior, and uprobe/uretprobe seccomp interactions.

## Important APIs/data structures
- Uses `kselftest_harness.h` test macros, `struct sock_filter`, `struct sock_fprog`, local copies of seccomp ABI constants, and fallback definitions for notification ioctls.
- Defines compatibility copies of `struct seccomp_data`, `struct seccomp_metadata`, `struct seccomp_notif`, `struct seccomp_notif_resp`, `struct seccomp_notif_addfd`, and notification size structures.
- Major fixtures include `TRAP`, `precedence`, `TRACE_poke`, `TRACE_syscall`, `TSYNC`, `O_SUSPEND_SECCOMP`, and `UPROBE`.
- Helper paths cover `filecmp`, tracer setup/teardown, architecture-specific syscall register access, user-notification filter installation, `/proc` state parsing, and uprobe perf-event setup.

## Control flow
Each `TEST` or `TEST_F` installs narrowly scoped filters with `prctl(PR_SET_SECCOMP)` or `seccomp()`, then performs syscalls expected to be allowed, killed, trapped, traced, restarted, or mediated by user notification. Tracing tests fork a tracer process, attach with ptrace, and rewrite syscall numbers or return values. TSYNC tests create pthread siblings and validate filter synchronization results. User-notification tests create listener fds, fork children that block in filtered syscalls, receive and reply through seccomp ioctls, and check pid namespaces, dead tasks, fifo ordering, addfd, and signal behavior.

## Dependencies
The suite depends on seccomp, seccomp filter, no-new-privs, ptrace, pthreads, kcmp when available, clone3 for selected tests, pid/user namespaces for selected notification cases, procfs, perf uprobe event sources for the uprobe fixture, and architecture-specific ptrace register layouts.

## Integration points
It integrates with the seccomp selftest Makefile as the comprehensive ABI regression binary. It also reaches into the clone3 selftest helper header for `sys_clone3`, uses kselftest result reporting, and exercises kernel UAPI exposed through `linux/seccomp.h`, `linux/filter.h`, ptrace, perf, and `/proc`.

## Risks
- Many tests are timing-sensitive because they coordinate ptrace stops, signals, sleeping notification waiters, and polling for task states.
- Behavior varies with capabilities, namespaces, architecture register ABI, kernel config, and availability of newer seccomp flags.
- The file carries many local fallback ABI definitions, so stale constants can hide host-header mismatches.
- Uprobe coverage depends on debugfs/sysfs perf event support and architecture-specific optimized-probe behavior.

## Test/build signals
Build signals are successful compilation and link with pthread and capability support. Runtime signals are kselftest pass/skip/fail output for the large seccomp matrix; skips are expected where kernel features such as clone3, namespaces, SGX-adjacent uprobe syscalls, or specific seccomp flags are unavailable.
