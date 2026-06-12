# Research: sources/linux/tools/perf/pmu-events/arch/x86/lunarlake/uncore-memory.json

## Purpose

This file defines Lunar Lake integrated memory controller uncore events for perf. The events count DRAM read and write CAS commands, DRAM thermal states, and total data movement in 32-byte chunks.

The purpose is to expose package-scoped memory-controller telemetry through named perf events instead of raw uncore encodings.

## Important APIs/data structures

The file is a JSON array with five event objects. The key event names are `UNC_M_CAS_COUNT_RD`, `UNC_M_CAS_COUNT_WR`, `UNC_M_DRAM_THERMAL_HOT`, `UNC_M_DRAM_THERMAL_WARM`, and `UNC_M_TOTAL_DATA`.

All events use `Unit: iMC`, `PerPkg: 1`, and counters `0,1,2,3,4`. The two thermal events include `Experimental: 1`, while the CAS and total data events are normal entries. `UNC_M_TOTAL_DATA` specifies that data transfers are counted in 32-byte chunks per DDR channel.

## Control flow

The file has no procedural control flow. Perf parses each event object, generates or loads event metadata for the `iMC` uncore PMU, and programs one of the allowed counters when a user requests the event.

At measurement time, package-level scoping and channel interpretation matter: these are not per-thread counts. The event table provides the raw event code and counter constraints, while perf's uncore PMU driver is responsible for mapping the event to hardware instances.

## Dependencies

The file depends on perf's uncore event schema, the `iMC` unit name, and Lunar Lake integrated memory controller PMU encodings. It also depends on perf honoring `PerPkg` and the `Experimental` marker.

The event descriptions assume knowledge of DRAM commands and thermal states. Any higher-level bandwidth metric would need to apply the 32-byte scale for `UNC_M_TOTAL_DATA` and account for package or channel aggregation outside this file.

## Integration points

These events integrate with perf uncore counting, memory bandwidth analysis, and platform thermal diagnostics. `UNC_M_CAS_COUNT_RD` and `UNC_M_CAS_COUNT_WR` can feed read/write command-rate analysis. `UNC_M_TOTAL_DATA` can feed bandwidth-style metrics after multiplying by 32 bytes and considering elapsed time. The thermal events can be surfaced for platform state observation when experimental events are enabled or displayed.

## Risks

The main risk is misinterpreting units and scope. Counts are package-level uncore memory-controller events, not core-local events. `UNC_M_TOTAL_DATA` counts 32-byte chunks, so treating the raw count as bytes would understate traffic by a factor of 32.

The thermal events are marked experimental, so their stability, availability, or exact semantics may be weaker than the CAS and data-count events. Counter availability also depends on the `iMC` PMU implementation exposing counters 0 through 4.

## Test/build signals

Useful signals include successful `jq` parsing, generated perf tables accepting all five events, and `perf list` showing them under the `iMC` uncore unit. Hardware validation should check that CAS and total-data counts change under memory traffic and that experimental thermal events are either available or clearly reported as unsupported.

For this work item, `jq` parsed the file as a five-element JSON array.
