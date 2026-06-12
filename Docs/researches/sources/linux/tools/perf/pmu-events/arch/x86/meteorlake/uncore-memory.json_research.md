# Research: sources/linux/tools/perf/pmu-events/arch/x86/meteorlake/uncore-memory.json

## Purpose

This file defines Meteor Lake uncore memory-controller events for perf. It covers free-running memory-controller read, write, and total request counters for memory controllers 0 and 1, plus programmable integrated memory controller events for DRAM activation, CAS, precharge, thermal state, and data-transfer counts.

The file contains 18 package-scoped events.

## Important APIs/Data Structures

The JSON event records use these fields:

- `EventName`: aliases such as `UNC_MC0_RDCAS_COUNT_FREERUN`, `UNC_MC1_TOTAL_REQCOUNT_FREERUN`, `UNC_M_CAS_COUNT_RD`, and `UNC_M_TOTAL_DATA`.
- `Unit`: either `imc_free_running_0`, `imc_free_running_1`, or `iMC`.
- `EventCode`: `0xff` for free-running counters and specific selectors for programmable iMC events.
- `Counter`: fixed free-running counter numbers for MC0 and MC1, or `0,1,2,3,4` for programmable iMC counters.
- `UMask`: present on free-running events, distinguishing read CAS, write CAS, and total request counts.
- `PerPkg`: `1`, indicating package-level uncore scope.
- `Experimental`: present on DRAM thermal warm/hot events.
- `PublicDescription`: present on free-running entries and clarifies request versus bandwidth semantics.

The free-running events count CAS commands or controller requests. The programmable data events count 32-byte chunks for read, write, and total DRAM transfer volume.

## Control Flow

There is no code path inside the JSON file. Perf's pmu-events generator converts each object into a generated table entry. At runtime, perf chooses the free-running or programmable iMC PMU named by `Unit`, applies the counter constraints, and reports counts at package scope. Consumers can derive approximate DRAM bandwidth by scaling `UNC_M_*_DATA` counts by 32 bytes, while request counters should be interpreted separately from bandwidth because writes may merge.

## Dependencies

The file depends on kernel support for Meteor Lake uncore memory PMUs, including `imc_free_running_0`, `imc_free_running_1`, and `iMC`. It also depends on perf preserving fixed counter identifiers and distinguishing free-running event semantics from normal programmable event semantics.

## Integration Points

Integration points include `perf list` memory uncore aliases, `perf stat` package-level memory measurements, and higher-level metrics for DRAM bandwidth, read/write mix, page activity, and memory-controller thermal state. The free-running MC0/MC1 aliases integrate with tooling that wants always-on controller counters, while `UNC_M_*` aliases integrate with programmable iMC event groups.

## Risks

The free-running counters have specific counter numbers; remapping them as generic counters would produce invalid measurements. Request counts are not the same as transferred bytes, and the descriptions warn that write requests can merge before DRAM commands. `UNC_M_DRAM_THERMAL_HOT` and `UNC_M_DRAM_THERMAL_WARM` are experimental and should not be used as stable regression gates without hardware validation. The data events count 32-byte chunks, so downstream metrics must scale correctly.

## Test/Build Signals

Build validation should parse the JSON and generate uncore memory entries without losing `Unit`, `Counter`, `PerPkg`, or `Experimental`. Runtime signals include `perf list` showing MC0, MC1, and `UNC_M_*` aliases, `perf stat` accepting representative free-running and programmable iMC events, and derived bandwidth tests confirming that read/write/total data counters scale by 32 bytes per count.
