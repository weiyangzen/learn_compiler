# Research: sources/linux/tools/testing/selftests/powerpc/security/flush_utils.h

## Purpose
Shared constants and prototypes for PowerPC cache flush and speculation mitigation selftests. This file has 24 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `syscall_loop`, `syscall_loop_uaccess`, `set_dscr`. Key macros/constants: `_SELFTESTS_POWERPC_SECURITY_FLUSH_UTILS_H`, `CACHELINE_SIZE`, `PERF_L1D_READ_MISS_CONFIG`.

## Control Flow
The header has no standalone runtime path. Callers include it to obtain constants, prototypes, inline helpers, or validation routines that are executed from neighboring tests.

## Dependencies
Explicit includes/imports: no explicit includes. Additional dependencies: perf counters, cache-line assumptions, mitigation sysfs/debugfs state, and PowerPC SPR access.

## Integration Points
Integrates with security mitigation selftests, perf-event measurement helpers, branch/cache assembly loops, and kernel mitigation controls exposed through sysfs or debugfs.

## Risks
perf counter availability, privilege policy, and PMU event choice can change measured results.

## Test/Build Signals
Build success of including tests is the primary signal; there is no standalone binary for this header. Counter deltas are part of the correctness signal, not just performance measurements.
