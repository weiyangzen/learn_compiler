# Research: sources/linux/tools/perf/arch/powerpc/util/mem-events.h

## Purpose
- Declares the PowerPC memory-event template array for PMU initialization.

## Important APIs/Data Structures
- `extern struct perf_mem_event perf_mem_events_power[PERF_MEM_EVENTS__MAX]` is the exported declaration.
- The include guard `_POWER_MEM_EVENTS_H` scopes the header.

## Control Flow
- No runtime logic is present.
- Consumers include the header to assign the PowerPC table to PMUs.

## Dependencies
- Requires generic memory-event types to be visible to including code.
- Pairs with `mem-events.c` for the definition.

## Integration Points
- Used by PowerPC PMU arch initialization.
- Keeps the table declaration architecture-local.

## Risks
- Include order matters because this header does not include the generic mem-events type declaration.
- Array-size changes in generic code must be reflected in the definition.

## Test/Build Signals
- Build signal is successful inclusion by PowerPC PMU code.
- Runtime coverage comes indirectly through `perf mem` on PowerPC.
