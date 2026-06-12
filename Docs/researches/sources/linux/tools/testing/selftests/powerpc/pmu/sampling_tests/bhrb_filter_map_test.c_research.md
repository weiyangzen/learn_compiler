# Research: sources/linux/tools/testing/selftests/powerpc/pmu/sampling_tests/bhrb_filter_map_test.c

## Purpose
Programs a sampled PowerPC PMU event and validates branch-history rolling buffer filter map support and expected rejection/acceptance of branch sample filter combinations by reading interrupt-register samples from a perf mmap buffer.

## Important APIs/Data Structures
- Data structures/types referenced or defined: `struct event`.
- Important functions/entry points: `bhrb_filter_map_test()`, `main()`.
- Important macros/constants: `EventCode`.
- Uses the local `struct event` helper API for perf attributes, open/enable/read/close, or grouped PMU event setup.
- Touches Linux perf ABI objects such as `struct perf_event_attr`, raw PMU `config` values, sampling fields, breakpoint fields, or `perf_event_open`.
- Reads or writes PowerPC SPRs through `mfspr()`/`mtspr()` for MMCR, PMC, BESCR, EBB, or PVR state.

## Control Flow
`main()` is the executable entry point and returns the result of the PowerPC selftest harness or the local test routine. The test checks platform support, sets up a sampled event, mmaps the perf sample buffer, enables workload execution, collects samples, extracts interrupt registers, and compares decoded fields. Unsupported hardware, permissions, or PMU capabilities are handled through `SKIP_IF`/`SKIP_IF_MSG` guards before assertions run. Assertions use `FAIL_IF`/`FAIL_IF_EXIT`, so nonzero helper results or unexpected kernel responses become selftest failures.

## Dependencies
- Direct includes: `<stdio.h>`, `<stdlib.h>`, `"../event.h"`, `"misc.h"`, `"utils.h"`.
- Local dependencies stay within the PowerPC selftest support layer, notably `../event.h`, `misc.h`, `utils.h`.
- Depends on Linux perf_event ABI definitions and kernel PMU support exposed to userspace.

## Integration Points
- Integrates with the PowerPC selftest harness through `test_harness(...)`, producing standard pass/fail/skip results.
- Integrates with the local PMU event wrapper (`event.h`/`event.c`) for perf-event initialization, opening, reading, reporting, and close operations.
- Integrates with `sampling_tests/misc.*` for platform checks, event-code extraction, sample-buffer parsing, and register decoding.
- Integrates with PMU process helpers for child synchronization, CPU binding/load generation, address ranges, and perf_event_paranoid checks.
- The file belongs to `pmu/sampling_tests`; those tests share `event.c` and `misc.c` for PMU sampling functionality.

## Risks
- Raw PMU event encodings are architecture- and platform-specific; incorrect PVR/HWCAP gating can turn a valid test into a false failure.
- Counter overflow timing is workload-sensitive and can be affected by scheduling, privilege filters, or PMU freeze bits.

## Test/Build Signals
- Runtime signal is the executable returning the selftest harness or local test status from `main()`.
- Skip conditions are explicit for unsupported hardware, missing PMU/EBB features, permissions, or platform mismatches.
- Failure conditions are encoded as `FAIL_IF` assertions around syscalls, perf opens, reads, register values, and expected counts.
- A useful run signal is at least one collected perf sample with decoded interrupt registers matching the expected MMCR/MMCRA field values, or an explicit unsupported-platform skip.
