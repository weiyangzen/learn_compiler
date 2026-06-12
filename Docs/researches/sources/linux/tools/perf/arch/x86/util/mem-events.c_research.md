# Research: sources/linux/tools/perf/arch/x86/util/mem-events.c

## Purpose
This file defines the x86 architecture-specific perf memory event tables for Intel and AMD PMUs. These tables tell the generic perf memory-event layer which event strings, latency fields, and auxiliary events should be used for load/store or combined memory sampling.

## Important APIs/Data Structures
- `perf_mem_events_intel` defines Intel load-latency loads and stores.
- `perf_mem_events_intel_aux` uses a grouped `mem-loads-aux` plus `mem-loads,ldlat` load event and records auxiliary event code `MEM_LOADS_AUX`.
- `perf_mem_events_amd` defines the AMD `mem-ldst` combined event without latency.
- `perf_mem_events_amd_ldlat` defines an AMD latency-capable `mem-ldst` form.
- The local `E()` macro initializes `struct perf_mem_event` rows.

## Control Flow
There is no executable control flow in this file. PMU initialization code selects one of these arrays based on CPU vendor, PMU type, and PMU capabilities, then the generic memory-event layer consumes the selected table to generate event selectors.

## Dependencies
The file depends on `struct perf_mem_event` and `PERF_MEM_EVENTS__MAX` from `util/mem-events.h`, plus the declarations in the local `mem-events.h`. It is consumed by x86 PMU initialization in `pmu.c`.

## Integration Points
`perf_pmu__arch_init()` assigns these arrays to `pmu->mem_events`. Intel core PMUs get either the base or AUX load table depending on `mem-loads-aux` availability. AMD `ibs_op` gets the base or latency table depending on the `ldlat` cap.

## Risks
The tables must match the generic enum order implied by `PERF_MEM_EVENTS__MAX`; the null placeholder rows are significant. Event strings are PMU syntax fragments and can break memory profiling if PMU event names or modifiers change. The Intel AUX group relies on the hard-coded `MEM_LOADS_AUX` value.

## Test/Build Signals
Build signal is successful linkage with `pmu.c` and generic memory-event utilities. Runtime signals include `perf mem` generating Intel `mem-loads`/`mem-stores` events or AMD `mem-ldst` events according to detected PMU caps.
