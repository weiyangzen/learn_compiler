# Research: sources/linux/tools/testing/selftests/powerpc/pmu/event_code_tests/generic_events_valid_test.c

## Purpose
Validates generic perf hardware event type validity on supported PowerPC PMUs using perf event open/group operations and platform checks.

## Important APIs/Data Structures
- Data structures/types referenced or defined: `struct event`.
- Important functions/entry points: `generic_events_valid_test()`, `main()`.
- Uses the local `struct event` helper API for perf attributes, open/enable/read/close, or grouped PMU event setup.
- Touches Linux perf ABI objects such as `struct perf_event_attr`, raw PMU `config` values, sampling fields, breakpoint fields, or `perf_event_open`.
- Reads or writes PowerPC SPRs through `mfspr()`/`mtspr()` for MMCR, PMC, BESCR, EBB, or PVR state.

## Control Flow
`main()` is the executable entry point and returns the result of the PowerPC selftest harness or the local test routine. The test selects platform support first, initializes one or more event encodings, opens them alone or as a group, and treats expected open success/failure as the assertion. Unsupported hardware, permissions, or PMU capabilities are handled through `SKIP_IF`/`SKIP_IF_MSG` guards before assertions run. Assertions use `FAIL_IF`/`FAIL_IF_EXIT`, so nonzero helper results or unexpected kernel responses become selftest failures.

## Dependencies
- Direct includes: `<stdio.h>`, `<sys/prctl.h>`, `<limits.h>`, `"../event.h"`, `"../sampling_tests/misc.h"`.
- Local dependencies stay within the PowerPC selftest support layer, notably `../event.h`, `../sampling_tests/misc.h`.
- Depends on Linux perf_event ABI definitions and kernel PMU support exposed to userspace.

## Integration Points
- Integrates with the PowerPC selftest harness through `test_harness(...)`, producing standard pass/fail/skip results.
- Integrates with the local PMU event wrapper (`event.h`/`event.c`) for perf-event initialization, opening, reading, reporting, and close operations.
- Integrates with `sampling_tests/misc.*` for platform checks, event-code extraction, sample-buffer parsing, and register decoding.
- The file belongs to `pmu/event_code_tests`; those tests share event wrappers and sampling/platform helpers through the local Makefile.

## Risks
- Primary risk is silent drift between copied selftest helper definitions and the kernel/user ABI assumptions they model.

## Test/Build Signals
- Runtime signal is the executable returning the selftest harness or local test status from `main()`.
- Skip conditions are explicit for unsupported hardware, missing PMU/EBB features, permissions, or platform mismatches.
- Failure conditions are encoded as `FAIL_IF` assertions around syscalls, perf opens, reads, register values, and expected counts.
- A useful build/run signal is successful compilation in `pmu/event_code_tests` plus pass/skip on the target PowerPC PMU generation.
