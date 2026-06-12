# Research: sources/linux/tools/testing/selftests/proc/proc-subset-pid.c

## Purpose
Tests `proc` mounted with `subset=pid`, ensuring only pid directories and self/thread-self links remain visible while global files like cpuinfo are hidden.

## Important APIs/Data Structures
Important C entry points/helpers: `streq`, `make_private_proc`, `string_is_pid`, `main`. Includes: `assert.h`, `errno.h`, `sched.h`, `stdbool.h`, `stdlib.h`, `string.h`, `sys/mount.h`, `sys/types.h`, `sys/stat.h`, `fcntl.h`; plus 3 more. Defines/constants: none visible in this file. Kernel/libc calls visible in source: `open`, `unshare`, `mount`, `readlink`.

## Control Flow
Control flow enters `main()`, performs focused setup, executes the proc/prctl/ptrace/PTP operation under test, checks results with assertions or explicit return codes, and exits 0 on success.

## Dependencies
procfs runtime files, namespace support and privileges, mount/new-mount API support.

## Integration Points
Integrated into the procfs selftest suite built by `tools/testing/selftests/proc/Makefile`, targeting procfs ABI and namespace-sensitive behavior.

## Risks
assert-based checks abort immediately and are intended for test binaries rather than graceful libraries; namespace and mount operations are privilege- and kernel-config-sensitive; timing-sensitive loops can expose scheduling-dependent behavior.

## Test/Build Signals
Build signal is successful compilation by the relevant selftest Makefile; runtime exit 0 means pass and assertion failures or nonzero exits indicate regressions.
