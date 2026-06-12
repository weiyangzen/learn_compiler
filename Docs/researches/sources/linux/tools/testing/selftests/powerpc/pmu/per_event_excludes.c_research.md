# Research: sources/linux/tools/testing/selftests/powerpc/pmu/per_event_excludes.c

## Purpose
Tests per-event exclude flags by comparing counts for user, kernel, hypervisor, libc, and VDSO-visible execution regions.

## Important APIs/Data Structures
- Data structures/types referenced or defined: `struct event`.
- Important functions/entry points: `per_event_excludes()`, `main()`.
- Uses the local `struct event` helper API for perf attributes, open/enable/read/close, or grouped PMU event setup.
- Touches Linux perf ABI objects such as `struct perf_event_attr`, raw PMU `config` values, sampling fields, breakpoint fields, or `perf_event_open`.

## Control Flow
`main()` is the executable entry point and returns the result of the PowerPC selftest harness or the local test routine. Runtime follows the local selftest pattern: initialize events or helpers, run a focused workload, gather counts/state, and assert expected PMU behavior. Unsupported hardware, permissions, or PMU capabilities are handled through `SKIP_IF`/`SKIP_IF_MSG` guards before assertions run. Assertions use `FAIL_IF`/`FAIL_IF_EXIT`, so nonzero helper results or unexpected kernel responses become selftest failures.

## Dependencies
- Direct includes: `<elf.h>`, `<limits.h>`, `<stdio.h>`, `<stdbool.h>`, `<string.h>`, `<sys/prctl.h>`, `"event.h"`, `"lib.h"`, `"utils.h"`.
- Local dependencies stay within the PowerPC selftest support layer, notably `event.h`, `lib.h`, `utils.h`.
- Depends on Linux perf_event ABI definitions and kernel PMU support exposed to userspace.

## Integration Points
- Integrates with the PowerPC selftest harness through `test_harness(...)`, producing standard pass/fail/skip results.
- Integrates with the local PMU event wrapper (`event.h`/`event.c`) for perf-event initialization, opening, reading, reporting, and close operations.
- Integrates with PMU process helpers for child synchronization, CPU binding/load generation, address ranges, and perf_event_paranoid checks.

## Risks
- Primary risk is silent drift between copied selftest helper definitions and the kernel/user ABI assumptions they model.

## Test/Build Signals
- Runtime signal is the executable returning the selftest harness or local test status from `main()`.
- Skip conditions are explicit for unsupported hardware, missing PMU/EBB features, permissions, or platform mismatches.
- Failure conditions are encoded as `FAIL_IF` assertions around syscalls, perf opens, reads, register values, and expected counts.
