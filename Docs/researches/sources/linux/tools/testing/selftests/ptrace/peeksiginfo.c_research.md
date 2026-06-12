# Research: sources/linux/tools/testing/selftests/ptrace/peeksiginfo.c

## Purpose
Ptrace test for `PTRACE_PEEKSIGINFO`, including error paths and direct retrieval of private and shared pending signals.

## Important APIs/Data Structures
Important C entry points/helpers: `sys_rt_sigqueueinfo`, `sys_rt_tgsigqueueinfo`, `sys_ptrace`, `check_error_paths`, `check_direct_path`, `main`. Includes: `stdio.h`, `signal.h`, `unistd.h`, `errno.h`, `linux/types.h`, `sys/wait.h`, `sys/syscall.h`, `sys/user.h`, `sys/mman.h`, `linux/ptrace.h`. Defines/constants: `_GNU_SOURCE`, `SIGNR`, `TEST_SICODE_PRIV`, `TEST_SICODE_SHARE`, `PAGE_SIZE`, `err`. Kernel/libc calls visible in source: `mmap`, `munmap`, `fork`, `ptrace`, `waitpid`.

## Control Flow
Control flow enters `main()`, performs focused setup, executes the proc/prctl/ptrace/PTP operation under test, checks results with assertions or explicit return codes, and exits 0 on success.

## Dependencies
ptrace API and tracee stop semantics, memory-management syscalls.

## Integration Points
Integrated into the ptrace selftest suite and exercises tracer/tracee behavior visible through kernel ptrace requests.

## Risks
timing-sensitive loops can expose scheduling-dependent behavior.

## Test/Build Signals
Build signal is successful compilation by the relevant selftest Makefile; runtime exit 0 means pass and assertion failures or nonzero exits indicate regressions.
