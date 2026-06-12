# Research: sources/linux/tools/testing/selftests/powerpc/pmu/event_code_tests/blacklisted_events_test.c

## Purpose
Validates rejecting blacklisted raw event codes and handling POWER9 Cumulus exclusions using perf event open/group operations and platform checks.

## Important APIs/Data Structures
- Data structures/types referenced or defined: `struct event`.
- Important functions/entry points: `check_for_power9_version()`, `blacklisted_events()`, `main()`.
- Important macros/constants: `PM_DTLB_MISS_16G`, `PM_DERAT_MISS_2M`, `PM_DTLB_MISS_2M`, `PM_MRK_DTLB_MISS_1G`, `PM_DTLB_MISS_4K`, `PM_DERAT_MISS_1G`, `PM_MRK_DERAT_MISS_2M`, `PM_MRK_DTLB_MISS_4K`, `PM_MRK_DTLB_MISS_16G`, `PM_DTLB_MISS_64K`, `PM_MRK_DERAT_MISS_1G`, `PM_MRK_DTLB_MISS_64K`, and other local constants.
- Uses the local `struct event` helper API for perf attributes, open/enable/read/close, or grouped PMU event setup.
- Reads or writes PowerPC SPRs through `mfspr()`/`mtspr()` for MMCR, PMC, BESCR, EBB, or PVR state.

## Control Flow
`main()` is the executable entry point and returns the result of the PowerPC selftest harness or the local test routine. The test selects platform support first, initializes one or more event encodings, opens them alone or as a group, and treats expected open success/failure as the assertion. Unsupported hardware, permissions, or PMU capabilities are handled through `SKIP_IF`/`SKIP_IF_MSG` guards before assertions run. Assertions use `FAIL_IF`/`FAIL_IF_EXIT`, so nonzero helper results or unexpected kernel responses become selftest failures.

## Dependencies
- Direct includes: `<stdio.h>`, `<sys/prctl.h>`, `<limits.h>`, `"../event.h"`, `"../sampling_tests/misc.h"`.
- Local dependencies stay within the PowerPC selftest support layer, notably `../event.h`, `../sampling_tests/misc.h`.

## Integration Points
- Integrates with the PowerPC selftest harness through `test_harness(...)`, producing standard pass/fail/skip results.
- Integrates with the local PMU event wrapper (`event.h`/`event.c`) for perf-event initialization, opening, reading, reporting, and close operations.
- Integrates with `sampling_tests/misc.*` for platform checks, event-code extraction, sample-buffer parsing, and register decoding.
- The file belongs to `pmu/event_code_tests`; those tests share event wrappers and sampling/platform helpers through the local Makefile.

## Risks
- Raw PMU event encodings are architecture- and platform-specific; incorrect PVR/HWCAP gating can turn a valid test into a false failure.

## Test/Build Signals
- Runtime signal is the executable returning the selftest harness or local test status from `main()`.
- Skip conditions are explicit for unsupported hardware, missing PMU/EBB features, permissions, or platform mismatches.
- Failure conditions are encoded as `FAIL_IF` assertions around syscalls, perf opens, reads, register values, and expected counts.
- A useful build/run signal is successful compilation in `pmu/event_code_tests` plus pass/skip on the target PowerPC PMU generation.
