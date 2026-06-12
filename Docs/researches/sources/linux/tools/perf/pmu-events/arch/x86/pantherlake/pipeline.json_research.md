# Research: sources/linux/tools/perf/pmu-events/arch/x86/pantherlake/pipeline.json

## Purpose

`pipeline.json` defines Panther Lake PMU event metadata for pipeline, execution, retirement, branch, top-down, and stall analysis. It is an architecture-specific Linux `perf` event catalog used to expose stable symbolic event names for Panther Lake core and atom PMU units.

The file covers 243 events across `cpu_core` and `cpu_atom`, including arithmetic divider activity, assists, branch retirement and misprediction, clocks, top-down slots, integer/vector instruction retirement, memory and dependency stalls, machine clears, LSD behavior, reservation-station state, uop dispatch/execution/retirement, and serialization events.

## Important APIs/Data Structures

The file is a JSON array of event descriptor objects. Important fields are:

- `EventName`: symbolic perf event name, such as `BR_INST_RETIRED.ALL_BRANCHES` or `TOPDOWN.SLOTS`.
- `BriefDescription` and optional `PublicDescription`: user-visible summaries for `perf list` and generated documentation.
- `EventCode` and optional `UMask`: raw event select and unit-mask encodings.
- `Counter`: allowed programmable counter set, commonly `0,1,2,3,4,5,6,7` for atom events and `0` through `9` for core events.
- `CounterMask`, `EdgeDetect`, and `Invert`: threshold, transition, and inverted-threshold qualifiers.
- `MSRIndex` and `MSRValue`: extra model-specific register programming for selected events.
- `SampleAfterValue`: default sampling period.
- `Unit`: distinguishes `cpu_core` from `cpu_atom`.
- `Deprecated`: marks compatibility aliases that should not be preferred for new tooling.

Major event families include `BR_INST_RETIRED`, `BR_MISP_RETIRED`, `CPU_CLK_UNHALTED`, `TOPDOWN`, `TOPDOWN_FE_BOUND`, `TOPDOWN_BE_BOUND`, `TOPDOWN_BAD_SPECULATION`, `UOPS_RETIRED`, `UOPS_DISPATCHED`, `UOPS_EXECUTED`, `INT_UOPS_EXECUTED`, `INT_VEC_RETIRED`, `INST_RETIRED`, `MACHINE_CLEARS`, `LD_BLOCKS`, `MEMORY_STALLS`, `ARITH`, and `SERIALIZATION`.

## Control Flow

The JSON has no executable control flow. Its effect is data-driven:

1. Perf's PMU event tooling includes the Panther Lake directory while generating event tables.
2. A user, script, or metric refers to an `EventName`.
3. Perf resolves that name to event select, mask, PMU unit, counter constraints, threshold modifiers, optional MSR programming, and sample defaults.
4. The kernel PMU driver programs a compatible counter and returns counts or samples.
5. Metrics and user workflows combine these counts into branch, pipeline, top-down, and stall diagnostics.

Core and atom entries can share event names while carrying different encodings, counters, and descriptions. The `Unit` field is therefore part of the dispatch path, not just documentation.

## Dependencies

This file depends on the perf PMU JSON schema, Panther Lake hardware event encodings, perf support for hybrid x86 PMUs, and kernel PMU handling for `cpu_core` and `cpu_atom`. It also depends on perf support for fixed or pseudo events where an event may omit ordinary programmable fields, such as selected top-down and fixed-counter names.

Several records depend on advanced qualifiers. `INT_MISC.BPCLEAR_CYCLES`, `INT_MISC.UNKNOWN_BRANCH_CYCLES`, `UOPS_RETIRED.MS`, and `UOPS_RETIRED.MS_SWITCHES` use MSR programming. `CPU_CLK_UNHALTED.PAUSE_INST`, `INT_MISC.CLEARS_COUNT`, `MACHINE_CLEARS.COUNT`, and `UOPS_RETIRED.MS_SWITCHES` use edge detection. `RS.EMPTY_COUNT`, `UOPS_EXECUTED.STALLS`, and `UOPS_RETIRED.STALLS` use inverted threshold semantics.

## Integration Points

The file integrates with `perf list`, `perf stat`, `perf record`, generated PMU event lookup tables, and architecture-specific metric formulas. Top-down analysis consumes `TOPDOWN.*` slot events and related frontend/backend/bad-speculation categories. Branch analysis consumes `BR_INST_RETIRED.*` and `BR_MISP_RETIRED.*`. Execution and retirement analysis consumes `UOPS_*`, `INST_RETIRED.*`, `INT_VEC_RETIRED.*`, and arithmetic events.

Deprecated aliases integrate with older perf scripts while steering users toward newer names. The hybrid core/atom split is also an integration point because metric formulas and command-line event selection must resolve the correct PMU unit on Panther Lake systems.

## Risks

The highest risk is silent semantic corruption from wrong encodings. A bad `UMask`, `CounterMask`, `Invert`, `EdgeDetect`, `MSRValue`, or `Unit` can produce plausible but incorrect counts, especially in derived top-down metrics.

Hybrid duplication is another risk. Same-named events on `cpu_core` and `cpu_atom` may not be interchangeable; copying descriptions or encodings between units can hide real hardware differences. Deprecated entries also need care: removing them can break scripts, but leaving unclear aliases can confuse event selection.

Events with specialized counter constraints or MSR side programming may fail at runtime or multiplex unexpectedly if generator validation only checks JSON syntax.

## Test/Build Signals

Useful signals include JSON validation with `jq .`, successful perf PMU event table generation, and no generator warnings about missing fields, deprecated aliases, or hybrid PMU units. On Panther Lake hardware, `perf list` should show representative `cpu_core` and `cpu_atom` events, and smoke tests should cover normal programmable events, top-down events, MSR-qualified events, edge-detect events, and inverted threshold events.

Metric-level validation should check that pipeline and top-down formulas using these names produce plausible nonnegative counts or ratios and that same-named core/atom events resolve to the intended PMU unit.
