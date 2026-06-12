# Research: sources/linux/tools/testing/selftests/prctl/disable-tsc-ctxt-sw-stress-test.c

## Purpose
Stress test for `PR_SET_TSC` state preservation across context switches, using one path that expects `rdtsc` faults and another that expects TSC reads to remain enabled.

## Important APIs/Data Structures
Important C entry points/helpers: `rdtsc`, `sigsegv_expect`, `segvtask`, `sigsegv_fail`, `rdtsctask`, `main`. Includes: `stdio.h`, `stdlib.h`, `unistd.h`, `signal.h`, `inttypes.h`, `wait.h`, `sys/prctl.h`, `linux/prctl.h`. Defines/constants: `PR_GET_TSC`, `PR_SET_TSC`, `PR_TSC_ENABLE`, `PR_TSC_SIGSEGV`. Kernel/libc calls visible in source: `fork`, `prctl`.

## Control Flow
Control flow enters `main()`, performs focused setup, executes the proc/prctl/ptrace/PTP operation under test, checks results with assertions or explicit return codes, and exits 0 on success.

## Dependencies
Linux prctl API, x86 TSC instruction support.

## Integration Points
Integrated into the prctl selftest suite built by `tools/testing/selftests/prctl/Makefile`, targeting user-visible prctl ABI behavior.

## Risks
TSC tests are architecture-specific and rely on signal recovery from faulting instructions; timing-sensitive loops can expose scheduling-dependent behavior.

## Test/Build Signals
Build signal is successful compilation by the relevant selftest Makefile; runtime exit 0 means pass and assertion failures or nonzero exits indicate regressions.
