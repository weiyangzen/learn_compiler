# Research: sources/linux/tools/perf/arch/arm64/util/mem-events.c

## Purpose
- Defines arm64 memory profiling event templates backed by Arm SPE load, store, and combined load/store filters.

## Important APIs/Data Structures
- `perf_mem_events_arm[]` is indexed by `PERF_MEM_EVENTS__MAX` slots.
- The `E()` macro initializes `struct perf_mem_event` fields including tag, PMU format string, latency requirement, and AUX flag.
- Events are named `spe-load`, `spe-store`, and `spe-ldst`.

## Control Flow
- The file is declarative; generic memory-event code selects entries by index and formats them with a PMU name and optional latency.
- Load and combined entries set `ldlat` true so the caller supplies minimum latency.

## Dependencies
- Depends on `util/mem-events.h` for `struct perf_mem_event` and `PERF_MEM_EVENTS__MAX`.
- Assumes Arm SPE PMU parameters such as `ts_enable`, `pa_enable`, `load_filter`, `store_filter`, and `min_latency`.

## Integration Points
- Used by arm64 PMU/mem command paths to translate `perf mem` requests into SPE event strings.
- Pairs with the declaration in `mem-events.h`.

## Risks
- Template strings are PMU ABI; a parameter rename in the SPE driver breaks `perf mem` setup.
- The store event has no latency placeholder, so callers must not treat every event as latency-parametric.

## Test/Build Signals
- Build signal is successful compilation against generic memory-event structures.
- Runtime signal is `perf mem` resolving arm64 SPE load/store event strings.
