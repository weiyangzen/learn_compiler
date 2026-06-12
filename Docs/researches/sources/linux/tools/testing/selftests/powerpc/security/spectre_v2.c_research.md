# Research: sources/linux/tools/testing/selftests/powerpc/security/spectre_v2.c

## Purpose
Uses branch prediction perf counters and mitigation sysfs state to validate Spectre v2 branch predictor mitigations. This file has 235 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `do_count_loop`, `setup_event`, `spectre_v2_test`, `main`. Data structures: `event`. Key macros/constants: `__SANE_USERSPACE_TYPES__`, `PM_BR_PRED_CCACHE`, `PM_BR_MPRED_CCACHE`, `PM_BR_PRED_PCACHE`, `PM_BR_MPRED_PCACHE`.

## Control Flow
`main()` registers the named case with `test_harness`; enters transactional memory paths and checks abort or checkpointed state; programs perf events and reads counters around the workload.

## Dependencies
Explicit includes/imports: `sys/types.h`, `stdint.h`, `malloc.h`, `unistd.h`, `stdlib.h`, `string.h`, `stdio.h`, `sys/prctl.h`, `utils.h`, `../pmu/event.h`. Additional dependencies: perf counters, cache-line assumptions, mitigation sysfs/debugfs state, and PowerPC SPR access.

## Integration Points
Integrates with security mitigation selftests, perf-event measurement helpers, branch/cache assembly loops, and kernel mitigation controls exposed through sysfs or debugfs.

## Risks
HTM availability varies by processor, compatibility mode, and synthetic TM behavior; perf counter availability, privilege policy, and PMU event choice can change measured results.

## Test/Build Signals
The binary returns the `test_harness` result and prints pass/fail/skip diagnostics for the named case. Feature probes may skip on unsupported hardware or kernel configuration. Counter deltas are part of the correctness signal, not just performance measurements. TM abort causes and `TEXASR`/`tcheck` state are important runtime signals.
