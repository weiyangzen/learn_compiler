# Research: sources/linux/tools/perf/pmu-events/arch/x86/lunarlake/pipeline.json

## Purpose

This file is the main Lunar Lake pipeline and execution PMU event catalog for perf. It defines raw event descriptions for divide activity, assists, branch retirement and misprediction, clocks, cycle activity, execution port use, retired instructions, machine clears, top-down slots, frontend/backend bound categories, uop issue/dispatch/retirement, and related pipeline stalls.

The file gives perf stable symbolic event names for both `cpu_core` and `cpu_atom` PMUs in a hybrid Lunar Lake system. It is broad enough to support low-level `perf stat` usage and higher-level top-down analysis metrics.

## Important APIs/data structures

The file is a JSON array of 239 event objects. Common fields are `EventName`, `EventCode`, `UMask`, `Counter`, `CounterMask`, `Unit`, `BriefDescription`, `PublicDescription`, and `SampleAfterValue`. Some entries are marked with `Deprecated`, and some names are intentionally repeated across `cpu_core` and `cpu_atom` with different encodings.

Major event families include `ARITH.*` divider activity and uops; `ASSISTS.ANY`; `BR_INST_RETIRED.*` and `BR_MISP_RETIRED.*`; `CPU_CLK_UNHALTED.*`; `INST_RETIRED.*`; `INT_MISC.*`; `MACHINE_CLEARS.*`; `TOPDOWN.*`, `TOPDOWN_BE_BOUND.*`, `TOPDOWN_FE_BOUND.*`, `TOPDOWN_BAD_SPECULATION.*`, and `TOPDOWN_RETIRING.*`; `UOPS_DECODED.*`, `UOPS_DISPATCHED.*`, `UOPS_EXECUTED.*`, `UOPS_ISSUED.*`, and `UOPS_RETIRED.*`.

The `Unit` field is essential because many semantically similar or identically named events have different raw encodings on core and atom PMUs. `CounterMask` changes event interpretation for cycle-counting variants, and `Deprecated` marks events that should remain parseable but should not be preferred.

## Control flow

The file contains no procedural code. Its effective control flow is the perf PMU event pipeline: parse the JSON array, generate C tables or runtime event metadata, expose event names to users, and translate selected names into hardware event programming fields at measurement time.

For duplicate event names, resolution must include the PMU unit. For top-down events, perf and metric formulas can combine the raw slot and bound-category events into higher-level analysis. For deprecated events such as atom `ARITH.DIV_OCCUPANCY` and `ARITH.DIV_UOPS`, tooling should still parse them but may hide or de-emphasize them depending on existing perf policy.

## Dependencies

The file depends on the perf PMU events JSON schema and on Intel Lunar Lake raw PMU encodings for both `cpu_core` and `cpu_atom`. It also depends on perf's hybrid PMU naming, top-down metric support, and counter scheduler behavior for allowed counter lists.

Higher-level metric files may depend on these event names when calculating top-down pipeline categories. The file also depends on conventions used across the pmu-events tree for aliases, public descriptions, sample-after values, and deprecation markers.

## Integration points

This catalog integrates with `perf list`, event parser resolution, `perf stat`, sampling setup through `SampleAfterValue`, and top-down metric groups. The `TOPDOWN.*` and `TOPDOWN_*` families are likely consumed by Lunar Lake metric formulas for frontend bound, backend bound, retiring, bad speculation, memory bound, and branch misprediction categories.

Branch and instruction retirement events integrate with common performance workflows, while machine clear and serialization events provide diagnosis points for pipeline recovery and ordering stalls. Uop dispatch, issue, and retirement events connect the file to port-utilization and backend-bound analysis.

## Risks

The largest risk is mismatched encodings between core and atom variants. Many names are shared, but raw `EventCode`, `UMask`, and counter availability can differ. A resolver or report that ignores `Unit` can produce invalid or misleading measurements.

The file also has semantic risks around alias-like and deprecated events. Users may choose older names if deprecation is not surfaced. Counter masks and edge-like meanings need careful preservation because small field changes can transform a count from occurrences to cycles. Because this file feeds top-down analysis, an incorrect low-level event can distort many derived metrics.

## Test/build signals

Useful checks include `jq` parsing, perf PMU event table generation, and `perf list` inspection for Lunar Lake pipeline events. More complete validation would run `perf stat` event selections on hardware for representative families such as `BR_INST_RETIRED.ALL_BRANCHES`, `CPU_CLK_UNHALTED.THREAD`, `TOPDOWN.SLOTS`, and `UOPS_RETIRED.SLOTS` on the appropriate PMU unit.

For this work item, `jq` parsed the file and reported 239 event objects.
