# Research: sources/linux/tools/perf/arch/powerpc/util/mem-events.c

## Purpose
- Defines PowerPC memory profiling event templates for generic perf memory-event handling.

## Important APIs/Data Structures
- `perf_mem_events_power[]` contains load, store, and empty placeholder entries.
- `ldlat-loads` maps to `%s/mem-loads/` and `ldlat-stores` maps to `%s/mem-stores/`.
- The `E()` macro initializes `struct perf_mem_event` fields.

## Control Flow
- The file is declarative; generic code indexes and formats the table.
- Neither load nor store entry requires a latency parameter in this table.

## Dependencies
- Depends on `util/mem-events.h` and the architecture declaration header.
- Assumes PowerPC PMUs expose `mem-loads` and `mem-stores` event names.

## Integration Points
- Attached to core PMUs by PowerPC `perf_pmu__arch_init()`.
- Supports `perf mem` event resolution on PowerPC.

## Risks
- PMU event-name drift breaks memory profiling without compile-time detection.
- The empty third slot must stay aligned with `PERF_MEM_EVENTS__MAX` expectations.

## Test/Build Signals
- Build signal is successful compilation of PowerPC memory events.
- Runtime signal is `perf mem` resolving `mem-loads` and `mem-stores` on PowerPC.
