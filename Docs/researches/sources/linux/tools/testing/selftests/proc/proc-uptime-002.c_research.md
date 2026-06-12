# Research: sources/linux/tools/testing/selftests/proc/proc-uptime-002.c

## Purpose
Cross-CPU monotonicity test for `/proc/uptime` and `CLOCK_BOOTTIME`, moving affinity across possible CPU ids while sampling.

## Important APIs/Data Structures
Important C entry points/helpers: `sys_sched_getaffinity`, `sys_sched_setaffinity`, `main`. Includes: `assert.h`, `errno.h`, `unistd.h`, `sys/syscall.h`, `stdlib.h`, `string.h`, `stdint.h`, `sys/types.h`, `sys/stat.h`, `fcntl.h`; plus 1 more. Defines/constants: none visible in this file. Kernel/libc calls visible in source: `open`.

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
