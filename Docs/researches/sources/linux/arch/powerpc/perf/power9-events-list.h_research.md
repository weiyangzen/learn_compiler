# Research: sources/linux/arch/powerpc/perf/power9-events-list.h

## Purpose
Provides the raw POWER9 event-code catalog included by `power9-pmu.c` to build its event enum. It is data, not executable control logic.

## Important APIs/Data Structures
- `EVENT(name, code)` macro invocations define the event enum values in the includer.
- Contains generic events, cache/TLB events, alternate encodings, blacklisted events, and memory sampling events (`MEM_LOADS`, `MEM_STORES`).

## Control Flow
- No standalone control flow.
- When included with `#define EVENT(...)`, each line expands into an enum constant in the caller.
- Comments document how memory profiling events depend on MMCRA threshold/sample fields.

## Dependencies
- Requires an includer to define `EVENT`.
- Semantically coupled to POWER9 raw encoding rules implemented in `power9-pmu.c` and ISA 2.07 helpers.

## Integration Points
- Consumed directly by `power9-pmu.c` to populate the event namespace.
- Blacklisted event entries correspond to runtime errata handling in `init_power9_pmu()`.
- `MEM_LOADS` and `MEM_STORES` integrate with perf memory profiling support.

## Risks
- This file has no validation by itself; bad encodings propagate into perf-visible events.
- Alternate and blacklisted values must stay synchronized with PMU errata logic and documentation.
- Comments describe encoded fields, so mismatches between comments and values would mislead future maintenance.

## Test/Build Signals
- Build signal is successful inclusion by `power9-pmu.c`.
- Runtime signal is `perf list` showing these events with expected raw values and blacklist behavior by POWER9 revision.
