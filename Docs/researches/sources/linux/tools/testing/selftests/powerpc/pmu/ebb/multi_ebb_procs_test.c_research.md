# Research: sources/linux/tools/testing/selftests/powerpc/pmu/ebb/multi_ebb_procs_test.c

## Purpose
Runs multiple EBB-enabled child processes concurrently to check that per-process EBB state remains isolated while each process receives interrupts.

## Important APIs/Data Structures
- Data structures/types referenced or defined: `struct sigaction`, `struct event`.
- Important functions/entry points: `sigint_handler()`, `cycles_child()`, `multi_ebb_procs()`, `main()`.
- Important macros/constants: `NR_CHILDREN`.
- Uses the local `struct event` helper API for perf attributes, open/enable/read/close, or grouped PMU event setup.
- Reads or writes PowerPC SPRs through `mfspr()`/`mtspr()` for MMCR, PMC, BESCR, EBB, or PVR state.

## Control Flow
`main()` is the executable entry point and returns the result of the PowerPC selftest harness or the local test routine. The test forks child work where needed, synchronizes through pipes or signals, and checks parent/child PMU interactions. The usual EBB path initializes a raw event, applies EBB-specific attributes, opens/enables it, programs PMC sample periods, runs a busy or assembly loop, then disables/freezes counters and validates EBB state. Unsupported hardware, permissions, or PMU capabilities are handled through `SKIP_IF`/`SKIP_IF_MSG` guards before assertions run. Assertions use `FAIL_IF`/`FAIL_IF_EXIT`, so nonzero helper results or unexpected kernel responses become selftest failures.

## Dependencies
- Direct includes: `<stdbool.h>`, `<stdio.h>`, `<stdlib.h>`, `<signal.h>`, `"ebb.h"`.
- Local dependencies stay within the PowerPC selftest support layer, notably `ebb.h`.

## Integration Points
- Integrates with the PowerPC selftest harness through `test_harness(...)`, producing standard pass/fail/skip results.
- Integrates with the local PMU event wrapper (`event.h`/`event.c`) for perf-event initialization, opening, reading, reporting, and close operations.
- Integrates with the EBB helper layer (`ebb.h`) for EBB event attributes, handler setup, counter freezing, and EBB state accounting.
- Integrates with PMU process helpers for child synchronization, CPU binding/load generation, address ranges, and perf_event_paranoid checks.

## Risks
- Raw PMU event encodings are architecture- and platform-specific; incorrect PVR/HWCAP gating can turn a valid test into a false failure.
- Counter overflow timing is workload-sensitive and can be affected by scheduling, privilege filters, or PMU freeze bits.
- Process tests are sensitive to synchronization errors and must clean up children on early failure paths.
- Stress loops can hang or run long if the expected interrupt/exception condition is lost or unsupported.

## Test/Build Signals
- Runtime signal is the executable returning the selftest harness or local test status from `main()`.
- Skip conditions are explicit for unsupported hardware, missing PMU/EBB features, permissions, or platform mismatches.
- Failure conditions are encoded as `FAIL_IF` assertions around syscalls, perf opens, reads, register values, and expected counts.
- A useful run signal is nonzero expected EBB count or expected EBB rejection, with clean event close and no unexpected SIGILL/SIGSEGV.
