# Research: sources/linux/tools/testing/selftests/powerpc/pmu/event.c

## Purpose
Provides the common perf_event_open syscall wrapper and struct event lifecycle helpers used by the PMU selftests.

## Important APIs/Data Structures
- Data structures/types referenced or defined: `struct perf_event_attr`, `struct event`.
- Important functions/entry points: `perf_event_open()`, `__event_init_opts()`, `event_init_opts()`, `event_init_named()`, `event_init()`, `event_init_sampling()`, `event_open_with_options()`, `event_open_with_group()`, `event_open_with_pid()`, `event_open_with_cpu()`, `event_open()`, `event_close()`, plus additional local helpers.
- Important macros/constants: `PERF_CURRENT_PID`, `PERF_NO_PID`, `PERF_NO_CPU`, `PERF_NO_GROUP`.
- Uses the local `struct event` helper API for perf attributes, open/enable/read/close, or grouped PMU event setup.
- Touches Linux perf ABI objects such as `struct perf_event_attr`, raw PMU `config` values, sampling fields, breakpoint fields, or `perf_event_open`.

## Control Flow
Initialization zeroes `struct event`, open calls the perf syscall, ioctl helpers enable/disable/reset, and read/report helpers consume the fixed read_format result.

## Dependencies
- Direct includes: `<unistd.h>`, `<sys/syscall.h>`, `<string.h>`, `<stdio.h>`, `<stdbool.h>`, `<sys/ioctl.h>`, `"event.h"`.
- Local dependencies stay within the PowerPC selftest support layer, notably `event.h`.
- Depends on Linux perf_event ABI definitions and kernel PMU support exposed to userspace.

## Integration Points
- Integrates with the local PMU event wrapper (`event.h`/`event.c`) for perf-event initialization, opening, reading, reporting, and close operations.

## Risks
- Counter overflow timing is workload-sensitive and can be affected by scheduling, privilege filters, or PMU freeze bits.

## Test/Build Signals
- The direct signal is successful build or inclusion by the companion selftest; runtime behavior is validated by callers.
