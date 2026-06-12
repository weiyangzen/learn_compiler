# Research: sources/linux/tools/testing/selftests/proc/proc-self-syscall.c

## Purpose
Checks that `/proc/self/syscall` reports the active raw `read` syscall number and arguments while the file is being read.

## Important APIs/Data Structures
Important C entry points/helpers: `sys_read`, `main`. Includes: `unistd.h`, `sys/syscall.h`, `sys/types.h`, `sys/stat.h`, `fcntl.h`, `errno.h`, `string.h`, `stdio.h`. Defines/constants: none visible in this file. Kernel/libc calls visible in source: `open`.

## Control Flow
Control flow enters `main()`, performs focused setup, executes the proc/prctl/ptrace/PTP operation under test, checks results with assertions or explicit return codes, and exits 0 on success.

## Dependencies
procfs runtime files.

## Integration Points
Integrated into the procfs selftest suite built by `tools/testing/selftests/proc/Makefile`, targeting procfs ABI and namespace-sensitive behavior.

## Risks
unsupported features or missing privileges may produce kselftest skip paths.

## Test/Build Signals
Build signal is successful compilation by the directory Makefile; runtime exit 0 means pass, exit 4 means kselftest skip, and other exits or assertions indicate failure.
