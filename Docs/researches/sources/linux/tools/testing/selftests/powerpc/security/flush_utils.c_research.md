# Research: sources/linux/tools/testing/selftests/powerpc/security/flush_utils.c

## Purpose
Shared helper implementation for cache-load loops, syscall loops, SIGILL handling, and DSCR setup used by flush mitigation tests. This file has 84 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `load`, `syscall_loop`, `syscall_loop_uaccess`, `sigill_handler`, `set_dscr`. Data structures: `utsname`, `sigaction`. Key macros/constants: `__SANE_USERSPACE_TYPES__`.

## Control Flow
installs signal handlers to inspect or perturb ucontext and restart behavior.

## Dependencies
Explicit includes/imports: `sys/types.h`, `stdint.h`, `unistd.h`, `signal.h`, `stdlib.h`, `string.h`, `stdio.h`, `sys/utsname.h`, `reg.h`, `utils.h`, `flush_utils.h`. Additional dependencies: perf counters, cache-line assumptions, mitigation sysfs/debugfs state, and PowerPC SPR access.

## Integration Points
Integrates with security mitigation selftests, perf-event measurement helpers, branch/cache assembly loops, and kernel mitigation controls exposed through sysfs or debugfs.

## Risks
signal-frame layout and restart behavior are ABI-sensitive and can fail only on specific endian or bitness combinations.

## Test/Build Signals
The binary returns zero on success and nonzero on failed checks; printed diagnostics identify the failed condition. Feature probes may skip on unsupported hardware or kernel configuration.
