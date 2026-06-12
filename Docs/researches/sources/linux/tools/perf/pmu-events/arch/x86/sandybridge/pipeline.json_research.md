# Research: sources/linux/tools/perf/pmu-events/arch/x86/sandybridge/pipeline.json

## Purpose

This file defines Sandy Bridge pipeline, branch, cycle, stall, uop, and execution-port events. Its 128 records cover branch execution and retirement, branch misprediction, unhalted cycles, cycle activity, instruction retirement, load blocks, loop stream detector behavior, machine clears, resource stalls, reservation station state, dispatched/executed/issued/retired uops, and per-port dispatch.

## Important APIs and Data Structures

The file uses the common core event object schema with `EventName`, `EventCode`, `UMask`, `BriefDescription`, `SampleAfterValue`, `Counter`, and optional qualifiers such as `CounterMask`, `AnyThread`, `EdgeDetect`, `Invert`, `PEBS`, and `PublicDescription`.

Major families include `BR_INST_EXEC`, `BR_INST_RETIRED`, `BR_MISP_EXEC`, `BR_MISP_RETIRED`, `CPU_CLK_UNHALTED`, `CYCLE_ACTIVITY`, `INST_RETIRED`, `INT_MISC`, `LD_BLOCKS`, `MACHINE_CLEARS`, `RESOURCE_STALLS`, `RS_EVENTS`, `UOPS_DISPATCHED`, `UOPS_DISPATCHED_PORT`, `UOPS_EXECUTED`, `UOPS_ISSUED`, and `UOPS_RETIRED`.

## Control Flow

The file has no executable branches. The effective data flow is from raw selector metadata into perf aliases and then into higher-level metric formulas. This file is a central dependency for top-down metrics because many formulas use its cycle, slot, recovery, branch, and uop-count aliases as denominators or category numerators.

## Dependencies

The file depends on Sandy Bridge core counter capacity from `counter.json`. It is tightly coupled to `snb-metrics.json`: metrics such as `tma_bad_speculation`, `tma_branch_mispredicts`, `tma_branch_resteers`, `tma_core_bound`, `tma_ports_utilization`, `tma_retiring`, `tma_heavy_operations`, and many `tma_info_*` metrics reference pipeline event names. It also combines with `frontend.json`, `cache.json`, `floating-point.json`, and `virtual-memory.json` in top-down formulas.

## Integration Points

Pipeline events are direct user aliases and the backbone of the Sandy Bridge top-down metric tree. They integrate with `metricgroups.json` through groups such as `Pipeline`, `Branches`, `Retire`, `BadSpec`, `PortsUtil`, `SMT`, and top-down levels. Per-port dispatch events provide detailed execution-resource signals used alongside floating-point and memory events.

## Risks

This file has high blast radius because many metrics depend on exact event names and count domains. Modifier fields such as `AnyThread`, `CounterMask`, `Invert`, and `EdgeDetect` must be preserved, or cycle/stall aliases can change meaning. Counter availability is also important: dense metric groups can require multiple pipeline events at once and may need multiplexing or constraints.

## Test and Build Signals

The file should parse as a JSON array of 128 event objects. Strong validation signals include successful resolution of every `snb-metrics.json` reference to branch, cycle, uop, and stall names; preservation of PEBS and AnyThread metadata; and absence of duplicate `EventName` aliases across the Sandy Bridge event set.
