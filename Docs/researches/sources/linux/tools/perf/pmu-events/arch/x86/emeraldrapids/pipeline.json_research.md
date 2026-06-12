# Research: sources/linux/tools/perf/pmu-events/arch/x86/emeraldrapids/pipeline.json

## Purpose

`pipeline.json` defines Emerald Rapids core PMU events related to instruction flow, pipeline activity, speculation, execution ports, retired instructions, uops, stalls, branches, top-down slots, and related pipeline resources. It is one of the architecture-specific event catalogs used by Linux `perf` to expose raw hardware events by stable symbolic names.

The file covers the main pipeline-analysis surface for Emerald Rapids: arithmetic divider activity, assists, branch retirement and misprediction, unhalted clocks, memory-stall cycle activity, execution port utilization, retired instruction classes, machine clears, reservation station state, top-down slot events, uop dispatch/execution/retirement, and vector instruction retirement.

## Important APIs/Data Structures

The file is a JSON array of 124 event objects. Each event object follows the perf PMU event schema and may contain:

- `EventName`: symbolic event name, such as `UOPS_EXECUTED.THREAD`.
- `EventCode`: event select encoding, absent for some fixed or pseudo events.
- `UMask`: unit mask for the selected event.
- `Counter`: allowed counter list.
- `CounterMask`: threshold qualifier for cycle/count events.
- `EdgeDetect`: edge-counting qualifier for transition/count style events.
- `Invert`: inverted comparison qualifier, used for stall or empty-count events.
- `MSRIndex` and `MSRValue`: extra model-specific register programming for selected events.
- `Deprecated`: marks compatibility aliases that should be replaced by newer names.
- `BriefDescription`, `PublicDescription`, and `SampleAfterValue`: user-facing metadata and default sampling period.

Major event families include:

- `ARITH`: divider and square-root activity, with deprecated aliases for older divider names.
- `ASSISTS`: microcode assist occurrences.
- `BR_INST_RETIRED` and `BR_MISP_RETIRED`: retired branch and mispredicted branch classes.
- `CPU_CLK_UNHALTED`: thread, reference, distributed, pause, and C0 wait clock events.
- `CYCLE_ACTIVITY`: cycles and stalls related to L1D, L2, and memory misses.
- `EXE_ACTIVITY`, `UOPS_DISPATCHED`, and `UOPS_EXECUTED`: execution resource and port utilization.
- `INST_RETIRED`, `UOPS_RETIRED`, `INT_VEC_RETIRED`, and `MISC*_RETIRED`: retired instruction/uop classes.
- `INT_MISC`, `MACHINE_CLEARS`, `RS`, and `RESOURCE_STALLS`: pipeline disruption and stall sources.
- `TOPDOWN`: slot events used by top-down microarchitecture analysis.

There are seven deprecated event records: `ARITH.DIVIDER_ACTIVE`, `ARITH.FP_DIVIDER_ACTIVE`, `ARITH.INT_DIVIDER_ACTIVE`, `RS_EMPTY.COUNT`, `RS_EMPTY.CYCLES`, `UOPS_EXECUTED.STALL_CYCLES`, and `UOPS_RETIRED.STALL_CYCLES`.

## Control Flow

The file itself has no executable control flow. Its records drive perf behavior through data selection and PMU programming:

1. Perf's event generation/loading path includes Emerald Rapids `pipeline.json` in the PMU event table.
2. A user or metric selects an event by `EventName`.
3. Perf resolves the record to hardware programming fields: event select, unit mask, counter constraints, threshold modifiers, edge detection, inversion, and optional MSR programming.
4. The kernel PMU driver schedules the event on compatible counters and collects counts or samples.
5. Higher-level metrics can combine these raw counts to calculate pipeline ratios, top-down categories, stall breakdowns, and branch behavior.

The top-down events provide an important data-driven path: `TOPDOWN.SLOTS`, `TOPDOWN.SLOTS_P`, `TOPDOWN.BACKEND_BOUND_SLOTS`, `TOPDOWN.BAD_SPEC_SLOTS`, `TOPDOWN.BR_MISPREDICT_SLOTS`, and `TOPDOWN.MEMORY_BOUND_SLOTS` supply slot counts that higher-level TMA metrics consume.

## Dependencies

This file depends on the perf PMU JSON schema and on Emerald Rapids-specific PMU event encodings. It also depends on perf support for fixed or pseudo event names without explicit `EventCode`, including `CPU_CLK_UNHALTED.REF_TSC`, `CPU_CLK_UNHALTED.THREAD`, `INST_RETIRED.ANY`, `INST_RETIRED.PREC_DIST`, and `TOPDOWN.SLOTS`.

Several events depend on advanced event modifiers:

- `EdgeDetect` for transition counting, such as `CPU_CLK_UNHALTED.PAUSE_INST`, `INT_MISC.CLEARS_COUNT`, and `MACHINE_CLEARS.COUNT`.
- `Invert` with `CounterMask` for inverted threshold conditions, such as `RS.EMPTY_COUNT`, `UOPS_EXECUTED.STALLS`, and `UOPS_RETIRED.STALLS`.
- `MSRIndex` `0x3F7` with specific `MSRValue` settings for `INT_MISC.UNKNOWN_BRANCH_CYCLES` and `UOPS_RETIRED.MS`.

The event families also depend on hardware counter availability. Many records allow counters `0` through `7`, but some fixed, top-down, or specialized events have implicit scheduling constraints handled by perf.

## Integration Points

`pipeline.json` integrates with perf event listing, event scheduling, sampling, and metric calculation. Users can select these names directly with `perf stat` or `perf record`, and metric formulas can reference them as named raw events.

Important integration points include:

- Top-down analysis metrics that consume `TOPDOWN.*`, `UOPS_RETIRED.*`, `UOPS_ISSUED.*`, and cycle events.
- Branch analysis workflows using `BR_INST_RETIRED.*` and `BR_MISP_RETIRED.*`.
- Frontend and decode analysis using `INST_DECODED.DECODERS`, `UOPS_DECODED.DEC0_UOPS`, and LSD events.
- Backend and execution analysis using `EXE_ACTIVITY.*`, `UOPS_DISPATCHED.PORT_*`, `UOPS_EXECUTED.*`, and `RESOURCE_STALLS.*`.
- Instruction mix analysis using `INST_RETIRED.*`, `INT_VEC_RETIRED.*`, `MISC2_RETIRED.LFENCE`, and `MISC_RETIRED.LBR_INSERTS`.
- Recovery and disruption analysis using `INT_MISC.*`, `MACHINE_CLEARS.*`, `LD_BLOCKS.*`, and `ASSISTS.ANY`.

Deprecated aliases preserve compatibility for older event names while steering users toward newer names, which is important for scripts that span multiple Intel PMU generations.

## Risks

The main risk is semantic drift between event names and hardware encodings. Pipeline metrics are often combined into ratios, so a wrong `UMask`, `CounterMask`, `Invert`, or `EdgeDetect` can silently corrupt higher-level analysis.

Deprecated aliases are useful but risky. Keeping both old and new names with the same or related encodings can confuse users, especially if descriptions are clearer on one alias than another. Removing them too aggressively would break existing perf scripts.

Events without explicit `EventCode` rely on perf's special handling for fixed counters or pseudo events. If generator or parser behavior changes, these records need targeted validation.

Scheduling constraints are another risk. Port, top-down, and threshold events can be constrained by counter availability or PMU capabilities. A syntactically valid event list may still fail or multiplex at runtime when too many constrained events are requested together.

## Test/Build Signals

Useful validation signals are:

- JSON syntax validation with `jq . sources/linux/tools/perf/pmu-events/arch/x86/emeraldrapids/pipeline.json`.
- PMU event table generation without warnings for deprecated events, missing event codes, threshold modifiers, or MSR fields.
- `perf list` output containing representative families such as `TOPDOWN.SLOTS`, `UOPS_EXECUTED.THREAD`, `BR_MISP_RETIRED.ALL_BRANCHES`, and `CPU_CLK_UNHALTED.THREAD`.
- Runtime smoke tests on compatible hardware with representative event classes: fixed/pseudo events, normal programmable events, edge-detect events, inverted threshold events, and MSR-qualified events.
- Metric validation that top-down and pipeline-derived metrics produce plausible nonnegative ratios and slot counts when using these named events.
