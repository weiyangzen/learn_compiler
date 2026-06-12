# Research: sources/linux/tools/testing/selftests/proc/fd-002-posix-eq.c

## Purpose
Procfs fd equivalence test ensuring descriptors reopened through `/proc/self/fd` and `/proc/thread-self/fd` refer to the same file object identity as the original descriptor.

## Important APIs/Data Structures
Important C entry points/helpers: `main`. Includes: `assert.h`, `stdio.h`, `sys/types.h`, `sys/stat.h`, `fcntl.h`, `unistd.h`. Defines/constants: none visible in this file. Kernel/libc calls visible in source: `open`, `fstat`.

## Control Flow
Control flow enters `main()`, performs focused setup, executes the proc/prctl/ptrace/PTP operation under test, checks results with assertions or explicit return codes, and exits 0 on success.

## Dependencies
procfs runtime files.

## Integration Points
Integrated into the procfs selftest suite built by `tools/testing/selftests/proc/Makefile`, targeting procfs ABI and namespace-sensitive behavior.

## Risks
assert-based checks abort immediately and are intended for test binaries rather than graceful libraries.

## Test/Build Signals
Build signal is successful compilation by the relevant selftest Makefile; runtime exit 0 means pass and assertion failures or nonzero exits indicate regressions.
