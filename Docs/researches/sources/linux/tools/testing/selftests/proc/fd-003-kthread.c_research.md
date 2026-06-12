# Research: sources/linux/tools/testing/selftests/proc/fd-003-kthread.c

## Purpose
Kernel-thread procfs fd-directory test that finds a kernel thread and verifies its `/proc/<pid>/fd` directory is empty and rejects numeric lookups.

## Important APIs/Data Structures
Important C entry points/helpers: `kernel_thread_fd`, `test_readdir`, `sys_statx`, `test_lookup_fail`, `test_lookup`, `main`. Includes: `sys/syscall.h`, `assert.h`, `dirent.h`, `limits.h`, `stdio.h`, `string.h`, `sys/types.h`, `sys/stat.h`, `fcntl.h`, `unistd.h`; plus 1 more. Defines/constants: `PF_KHTREAD`. Kernel/libc calls visible in source: `open`, `openat`, `read`.

## Control Flow
Control flow enters `main()`, performs focused setup, executes the proc/prctl/ptrace/PTP operation under test, checks results with assertions or explicit return codes, and exits 0 on success.

## Dependencies
procfs runtime files.

## Integration Points
Integrated into the procfs selftest suite built by `tools/testing/selftests/proc/Makefile`, targeting procfs ABI and namespace-sensitive behavior.

## Risks
assert-based checks abort immediately and are intended for test binaries rather than graceful libraries; timing-sensitive loops can expose scheduling-dependent behavior.

## Test/Build Signals
Build signal is successful compilation by the relevant selftest Makefile; runtime exit 0 means pass and assertion failures or nonzero exits indicate regressions.
