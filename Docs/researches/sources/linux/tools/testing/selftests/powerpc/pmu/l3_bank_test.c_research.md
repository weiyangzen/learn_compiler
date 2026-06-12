# Research: sources/linux/tools/testing/selftests/powerpc/pmu/l3_bank_test.c

## Purpose
Allocates memory and uses a raw PMU event to exercise L3-bank related counting over a simple memory-touch workload.

## Important APIs/Data Structures
- Data structures/types referenced or defined: `struct event`.
- Important functions/entry points: `l3_bank_test()`, `main()`.
- Important macros/constants: `MALLOC_SIZE`.
- Uses the local `struct event` helper API for perf attributes, open/enable/read/close, or grouped PMU event setup.

## Control Flow
`main()` is the executable entry point and returns the result of the PowerPC selftest harness or the local test routine. Runtime follows the local selftest pattern: initialize events or helpers, run a focused workload, gather counts/state, and assert expected PMU behavior. Unsupported hardware, permissions, or PMU capabilities are handled through `SKIP_IF`/`SKIP_IF_MSG` guards before assertions run. Assertions use `FAIL_IF`/`FAIL_IF_EXIT`, so nonzero helper results or unexpected kernel responses become selftest failures.

## Dependencies
- Direct includes: `<stdio.h>`, `<stdlib.h>`, `"event.h"`, `"utils.h"`.
- Local dependencies stay within the PowerPC selftest support layer, notably `event.h`, `utils.h`.

## Integration Points
- Integrates with the PowerPC selftest harness through `test_harness(...)`, producing standard pass/fail/skip results.
- Integrates with the local PMU event wrapper (`event.h`/`event.c`) for perf-event initialization, opening, reading, reporting, and close operations.
- Integrates with PMU process helpers for child synchronization, CPU binding/load generation, address ranges, and perf_event_paranoid checks.

## Risks
- Raw PMU event encodings are architecture- and platform-specific; incorrect PVR/HWCAP gating can turn a valid test into a false failure.

## Test/Build Signals
- Runtime signal is the executable returning the selftest harness or local test status from `main()`.
- Skip conditions are explicit for unsupported hardware, missing PMU/EBB features, permissions, or platform mismatches.
- Failure conditions are encoded as `FAIL_IF` assertions around syscalls, perf opens, reads, register values, and expected counts.
