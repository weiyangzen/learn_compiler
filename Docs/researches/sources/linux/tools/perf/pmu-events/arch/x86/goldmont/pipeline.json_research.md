# Research: sources/linux/tools/perf/pmu-events/arch/x86/goldmont/pipeline.json

## Purpose
This JSON array defines Goldmont core pipeline PMU events. Its 40 records cover retired branches, branch mispredicts, unhalted clocks, retired instructions, divider activity, machine clears, load blocking, issue-slot pressure, delivered uops, and retired uops.

## Important APIs/Data Structures
Each record is an event descriptor keyed by `EventName`, `EventCode`, `UMask`, `BriefDescription`, and `SampleAfterValue`. Many entries also carry `PublicDescription`, `Counter`, and `PEBS`. The event families are `BR_INST_RETIRED`, `BR_MISP_RETIRED`, `CPU_CLK_UNHALTED`, `INST_RETIRED`, `ISSUE_SLOTS_NOT_CONSUMED`, `LD_BLOCKS`, `MACHINE_CLEARS`, `UOPS_ISSUED`, `UOPS_NOT_DELIVERED`, and `UOPS_RETIRED`. The counter field distinguishes programmable counters `0,1,2,3` from fixed counter aliases for clocks and retired instructions.

## Control Flow
The file is declarative. A consumer selects an `EventName`, maps it to the encoded `EventCode` and `UMask`, then programs the requested generic or fixed counter. PEBS-capable records add sampling constraints but do not introduce procedural behavior in this file.

## Dependencies
The descriptors depend on the Goldmont PMU event encoding and on consumers honoring fixed-counter names, generic counter lists, `PEBS`, and sample periods. No metrics or cross-file formulas are declared here.

## Integration Points
The file integrates with the Goldmont PMU event catalog as the pipeline category. It supplies low-level events that higher-level analysis can combine with cache, memory, and virtual-memory events to reason about front-end, back-end, speculation, and retirement behavior.

## Risks
Branch event names have closely related variants, such as all branches, taken branches, calls, returns, and conditional branches; mixing them can distort ratios. Fixed-counter entries require different handling from programmable counter entries. PEBS flags must be preserved so sampled use does not silently fall back to an imprecise interpretation.

## Test/Build Signals
The file parsed as a JSON array with 40 records. Expected keys include `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, and optional `PEBS`. Sample periods present are `200003` and `2000003`.
