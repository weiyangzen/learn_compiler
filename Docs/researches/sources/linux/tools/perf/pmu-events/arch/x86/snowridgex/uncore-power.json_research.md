# Research: sources/linux/tools/perf/pmu-events/arch/x86/snowridgex/uncore-power.json

## Purpose

This JSON file defines Snow Ridge X power-control-unit uncore PMU events for perf. It gives names and encodings for package power, thermal, frequency, residency, phase-shedding, and throttling counters exposed by the PCU.

## Important APIs and Data Structures

The file is an array of 26 event records using `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, `Unit`, `PerPkg`, and `Experimental`. All records use `Unit: "PCU"` and are package-scoped through `PerPkg: "1"`. Representative event families include `UNC_P_FREQ_*` for frequency limits and transitions, `UNC_P_PKG_RESIDENCY_*` for C-state residency, `UNC_P_POWER_STATE_OCCUPANCY.*` for core-state occupancy buckets, `UNC_P_FIVR_PS_*` for voltage-regulator phase-shed residency, and `UNC_P_PROCHOT_*`/`UNC_P_VR_HOT_CYCLES` for thermal or power-limit signals.

## Control Flow

Perf consumes these records as declarative event definitions. A requested event such as `UNC_P_FREQ_MAX_POWER_CYCLES` maps to the PCU PMU unit, uses the listed event code, and is scheduled on counters `0,1,2,3`. Events without a `UMask` rely on the event code alone; occupancy events use `EventCode: 0x80` with different masks to select C-state buckets.

## Dependencies

The table depends on Snow Ridge X PCU event encoding and on perf recognizing the `PCU` uncore unit. It also depends on the convention that uncore events are package-level resources and not per logical CPU. The shared `Counter` field is a scheduling constraint for the PMU-event parser and runtime counter allocator.

## Integration Points

These events integrate with power and thermal performance investigations in perf. They connect CPU workload measurements to package-level limit reasons such as AVX frequency clipping, thermal upper limits, power upper limits, package C-state residency, and PROCHOT signals. They are naturally used with memory-controller uncore events from the same architecture to correlate bandwidth, residency, and power throttling.

## Risks

Because all counters are package scoped, reporting them beside per-thread core events can lead to incorrect attribution. Several `BriefDescription` values are terse duplicates of the event name, so downstream documentation must rely on the event naming and public descriptions. Events marked experimental may be less stable across kernel, firmware, or hardware revisions.

## Test/Build Signals

Build signals include successful JSON parsing and generated perf tables that retain `Unit: "PCU"` and package scope. Runtime signals include `perf list` exposing `UNC_P_*` names on Snow Ridge X and `perf stat` counting nonzero residency or throttling cycles under workloads that exercise frequency transitions, package C-states, AVX clipping, or thermal/power limits.
