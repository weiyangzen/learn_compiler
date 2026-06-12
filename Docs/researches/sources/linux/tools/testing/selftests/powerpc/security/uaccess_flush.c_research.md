# Research: sources/linux/tools/testing/selftests/powerpc/security/uaccess_flush.c

## Purpose
Measures uaccess flush behavior around user memory accesses issued from kernel entry paths. This file has 158 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `uaccess_flush_test`, `main`. Data structures: `perf_event_read`. Key macros/constants: `__SANE_USERSPACE_TYPES__`.

## Control Flow
`main()` registers the named case with `test_harness`; programs perf events and reads counters around the workload.

## Dependencies
Explicit includes/imports: `sys/types.h`, `stdint.h`, `malloc.h`, `unistd.h`, `signal.h`, `stdlib.h`, `string.h`, `stdio.h`, `utils.h`, `flush_utils.h`. Additional dependencies: perf counters, cache-line assumptions, mitigation sysfs/debugfs state, and PowerPC SPR access.

## Integration Points
Integrates with security mitigation selftests, perf-event measurement helpers, branch/cache assembly loops, and kernel mitigation controls exposed through sysfs or debugfs.

## Risks
perf counter availability, privilege policy, and PMU event choice can change measured results.

## Test/Build Signals
The binary returns the `test_harness` result and prints pass/fail/skip diagnostics for the named case. Feature probes may skip on unsupported hardware or kernel configuration. Counter deltas are part of the correctness signal, not just performance measurements.
