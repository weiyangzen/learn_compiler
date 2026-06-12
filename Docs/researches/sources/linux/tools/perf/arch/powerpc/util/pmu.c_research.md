# Research: sources/linux/tools/perf/arch/powerpc/util/pmu.c

## Purpose
- Performs PowerPC-specific PMU initialization by attaching memory-event templates to core PMUs.

## Important APIs/Data Structures
- `perf_pmu__arch_init(struct perf_pmu *pmu)` is the architecture PMU initialization hook.
- `pmu->mem_events` is assigned `perf_mem_events_power` when `pmu->is_core` is true.

## Control Flow
- The hook checks whether the PMU is a core PMU.
- Only core PMUs receive the PowerPC memory-event table.

## Dependencies
- Depends on generic `struct perf_pmu` and the local memory-event table.
- Compiled as part of PowerPC perf utility support.

## Integration Points
- Called during perf PMU discovery/initialization.
- Enables generic `perf mem` commands to find PowerPC load/store event templates.

## Risks
- Non-core PMUs with memory events are intentionally excluded.
- Incorrect `is_core` classification prevents table assignment.

## Test/Build Signals
- Build signal is successful PowerPC perf utility compilation.
- Runtime signal is core PMUs exposing `perf_mem_events_power` to memory-event commands.
