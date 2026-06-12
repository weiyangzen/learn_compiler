# Research: sources/linux/tools/perf/pmu-events/arch/x86/alderlake/pipeline.json

## Purpose

`pipeline.json` is the largest Alder Lake core PMU event file in this group. It defines 208 event records for arithmetic divider activity, assists, retired branches, branch mispredicts, unhalted clock counters, cycle activity, execution activity, retired instructions, miscellaneous retirement, resource stalls, reservation-station occupancy, serialization, top-down slots, decoded/dispatched/executed/issued/retired uops, and related pipeline behavior.

The file is central to perf's top-down and pipeline bottleneck analysis on Alder Lake. It also carries many compatibility aliases: 22 records are marked deprecated.

## Important APIs and Data Structures

The file is a JSON array of event dictionaries. Standard fields include `EventName`, `BriefDescription`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, and `Unit`.

Important optional fields include:

- `Deprecated`: compatibility records that point to newer event names or obsolete semantics.
- `CounterMask`, `EdgeDetect`, and `Invert`: qualifiers for cycle, threshold, and stall-style events.
- `MSRIndex` and `MSRValue`: used by selected front-end or uop-retirement filters, including `0x3F7`.
- `PublicDescription`: longer descriptions for selected events.

The main event families are `ARITH`, `ASSISTS`, `BR_INST_RETIRED`, `BR_MISP_RETIRED`, `CPU_CLK_UNHALTED`, `CYCLE_ACTIVITY`, `EXE_ACTIVITY`, `INST_DECODED`, `INST_RETIRED`, `INT_MISC`, `INT_VEC_RETIRED`, `LD_BLOCKS`, `LOAD_HIT_PREFETCH`, `LSD`, `MACHINE_CLEARS`, `MISC*_RETIRED`, `RESOURCE_STALLS`, `RS`, `RS_EMPTY`, `SERIALIZATION`, `TOPDOWN*`, `UOPS_DECODED`, `UOPS_DISPATCHED`, `UOPS_EXECUTED`, `UOPS_ISSUED`, and `UOPS_RETIRED`.

## Control Flow

The file is declarative. Runtime behavior follows the perf event path:

1. The pmu-events generator parses the JSON records.
2. Event aliases are generated for the Alder Lake `cpu_core` and `cpu_atom` PMUs.
3. User selections and metric expressions resolve aliases to raw PMU encodings.
4. Perf programs event select, umask, fixed counter, counter-mask, edge, invert, and MSR fields as needed.
5. Counts are consumed directly or by higher-level top-down and pipeline metrics.

Fixed counter entries such as `INST_RETIRED.*` and `CPU_CLK_UNHALTED.*` rely on fixed-counter metadata in the `Counter` field rather than only programmable counter lists.

## Dependencies

The file depends on perf support for x86 fixed counters, hybrid PMU units, counter masks, edge/invert qualifiers, and model-specific selector MSRs. It also depends on the top-down metric formulas that consume `TOPDOWN_*`, `CPU_CLK_UNHALTED.*`, `INST_RETIRED.*`, and uop-counting events.

Neighboring metric definitions use these records for groups such as `Pipeline`, `Retire`, `BadSpec`, `Branches`, `BrMispredicts`, `PortsUtil`, `MicroSeq`, `MachineClears`, and many `tma_*` categories.

## Integration Points

This file integrates deeply with perf's `perf stat` top-down output and metric evaluation. Clock and instruction events provide denominators for ratios. Branch and mispredict events support control-flow analysis. Uop issue, dispatch, execute, and retire events support back-end and slot-utilization metrics.

Deprecated records integrate with command-line compatibility. Fixed counter records integrate with perf scheduling differently from ordinary programmable events, so the `Counter` field is part of the API contract.

## Risks

The large number of duplicate event names is intentional but risky. The file has 181 unique names across 208 records, with duplicates such as `BR_INST_RETIRED.*`, `BR_MISP_RETIRED.*`, `CPU_CLK_UNHALTED.*`, `INST_RETIRED.*`, `UOPS_ISSUED.ANY`, and `UOPS_RETIRED.MS`. Deduplicating without `Unit`, fixed-counter, or encoding context would corrupt the table.

Deprecated records must be preserved carefully. Removing them can break scripts, but using them in new metrics can keep obsolete names alive.

Counter-mask and edge/invert fields change whether an event counts cycles, stalls, edges, or occurrences. Losing these qualifiers during conversion is a high-impact semantic bug.

Top-down events are denominator-sensitive. Wrong clock, slot, or uop events can make many derived metrics inaccurate even though raw counting still works.

## Test and Build Signals

Useful validation signals include:

- `jq empty sources/linux/tools/perf/pmu-events/arch/x86/alderlake/pipeline.json` succeeds.
- The file contains 208 records and 181 unique event names.
- Units are limited to `cpu_core` and `cpu_atom`.
- There are 22 deprecated records and fixed-counter entries such as `Fixed counter 0`, `Fixed counter 1`, `Fixed counter 2`, and `Fixed counter 3`.
- Representative aliases include `BR_INST_RETIRED.ALL_BRANCHES`, `BR_MISP_RETIRED.ALL_BRANCHES`, `CPU_CLK_UNHALTED.THREAD`, `INST_RETIRED.ANY`, `TOPDOWN.SLOTS`, and `UOPS_RETIRED.STALLS`.
- Perf generation should preserve fixed-counter, deprecated, counter-mask, edge, invert, and MSR metadata.
