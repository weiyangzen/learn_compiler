# Research: sources/linux/tools/testing/selftests/powerpc/pmu/event.h

## Purpose
Defines the struct event wrapper around perf_event_attr and the result layout returned by event_read, plus helper prototypes.

## Important APIs/Data Structures
- Data structures/types referenced or defined: `struct event`, `struct perf_event_attr`, `struct perf_event_mmap_page`.
- Uses the local `struct event` helper API for perf attributes, open/enable/read/close, or grouped PMU event setup.
- Touches Linux perf ABI objects such as `struct perf_event_attr`, raw PMU `config` values, sampling fields, breakpoint fields, or `perf_event_open`.

## Control Flow
Runtime follows the local selftest pattern: initialize events or helpers, run a focused workload, gather counts/state, and assert expected PMU behavior.

## Dependencies
- Direct includes: `<unistd.h>`, `<linux/perf_event.h>`, `"utils.h"`.
- Local dependencies stay within the PowerPC selftest support layer, notably `utils.h`.
- Depends on Linux perf_event ABI definitions and kernel PMU support exposed to userspace.
- Depends on mmap/mprotect behavior for sample buffers, shared synchronization memory, or protected-page fault tests.

## Integration Points
- Integrates with the local PMU event wrapper (`event.h`/`event.c`) for perf-event initialization, opening, reading, reporting, and close operations.

## Risks
- mmap buffer parsing and protected-page tests depend on page size, memory ordering, and correct signal/fault metadata.

## Test/Build Signals
- Header build signal is successful inclusion by its companion C/assembly tests without duplicate definitions or missing macros.
