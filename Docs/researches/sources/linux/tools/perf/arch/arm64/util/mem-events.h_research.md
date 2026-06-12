# Research: sources/linux/tools/perf/arch/arm64/util/mem-events.h

## Purpose
- Declares the arm64 memory-event template array for architecture PMU initialization code.

## Important APIs/Data Structures
- `extern struct perf_mem_event perf_mem_events_arm[PERF_MEM_EVENTS__MAX]` is the only exported symbol.
- The include guard `_ARM64_MEM_EVENTS_H` prevents duplicate declarations.

## Control Flow
- This header contributes no runtime logic.
- Consumers include it to attach arm64 memory-event templates to PMUs.

## Dependencies
- Requires `struct perf_mem_event` and `PERF_MEM_EVENTS__MAX` to be visible to including code.
- Pairs with the definition in `mem-events.c`.

## Integration Points
- Part of the arm64 `perf mem` event registration path.
- Keeps the data definition private to the architecture while exposing a typed declaration.

## Risks
- Array-size mismatches with the definition would be compile-time visible only where both declarations are checked.
- The header does not include the generic mem-events header itself, so include order matters.

## Test/Build Signals
- Build signal is successful inclusion by arm64 perf utility code.
- Runtime behavior is validated indirectly through `perf mem` event availability.
