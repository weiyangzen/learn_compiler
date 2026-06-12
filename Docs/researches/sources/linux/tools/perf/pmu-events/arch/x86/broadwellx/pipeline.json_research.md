# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwellx/pipeline.json

## Purpose

This file is a perf PMU event definition table for the BroadwellX x86 platform, focused on pipeline, branch, stall, uop, retirement, and unhalted-clock measurements. It is not executable code; it is structured JSON data consumed by the Linux perf PMU event generation path so named events such as `BR_INST_RETIRED.ALL_BRANCHES`, `CYCLE_ACTIVITY.STALLS_TOTAL`, and `UOPS_EXECUTED.THREAD` can be exposed to users and translated into hardware event encodings.

The table contains 137 event objects. Each object describes one measurable hardware event or event alias, including its public event name, raw event code and unit mask where applicable, allowed counters, sampling period, and optional modifiers such as PEBS precision, counter masks, inversion, edge detection, any-thread counting, and errata notes.

## Important APIs/Data Structures

The top-level data structure is a JSON array of event records. The mandatory fields present in every record are:

- `EventName`: the perf-visible symbolic event name, usually in `GROUP.EVENT` form.
- `BriefDescription`: a short explanation used for event listings and generated metadata.
- `Counter`: the counters that can host the event, usually `0,1,2,3`, with fixed-counter records for `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, `CPU_CLK_UNHALTED.THREAD_ANY`, and `CPU_CLK_UNHALTED.REF_TSC`.
- `SampleAfterValue`: the default sampling threshold.

Most programmable events also carry:

- `EventCode`: the raw architectural or model-specific event select value.
- `UMask`: the unit mask narrowing the event select to a specific condition.
- `PublicDescription`: a longer user-facing explanation. It is present on 94 of the 137 records.

Optional metadata fields encode hardware programming details:

- `CounterMask`: present on 32 records, used for thresholded cycle events such as cycle activity, uop execution width, LSD activity, and stall cycles.
- `Invert`: present on 6 records, usually paired with `CounterMask` to count cycles below a threshold or no-progress cycles.
- `EdgeDetect`: present on 2 records, used for transition/count-style events such as `MACHINE_CLEARS.COUNT` and `RS_EVENTS.EMPTY_END`.
- `AnyThread`: present on 13 records, marking core-wide counting across sibling logical threads.
- `PEBS`: present on 13 records; 10 use `PEBS: "1"` and 3 use `PEBS: "2"`.
- `Errata`: present on 4 records, documenting known Broadwell/BroadwellX caveats.

Major event families in the file are:

- Branch execution and retirement: `BR_INST_EXEC`, `BR_INST_RETIRED`, `BR_MISP_EXEC`, `BR_MISP_RETIRED`.
- Clock and instruction retirement baselines: `CPU_CLK_THREAD_UNHALTED`, `CPU_CLK_UNHALTED`, `INST_RETIRED`.
- Pipeline stalls and activity: `CYCLE_ACTIVITY`, `RESOURCE_STALLS`, `INT_MISC`, `RS_EVENTS`, `ILD_STALL`.
- Load and memory-ordering effects: `LD_BLOCKS`, `LD_BLOCKS_PARTIAL`, `LOAD_HIT_PRE`.
- Uop flow and execution width: `UOPS_ISSUED`, `UOPS_EXECUTED`, `UOPS_RETIRED`, `UOPS_DISPATCHED_PORT`, `UOPS_EXECUTED_PORT`.
- Recovery and assist conditions: `MACHINE_CLEARS`, `MOVE_ELIMINATION`, `OTHER_ASSISTS`, `ROB_MISC_EVENTS`, `LSD`.

## Control Flow

There is no runtime control flow in this file. Its effective flow is data-driven:

1. Perf's PMU event tooling parses the JSON array as part of the platform event database.
2. Each event record is validated and converted into generated C tables or runtime metadata.
3. At perf invocation time, a user-facing event name is matched against `EventName`.
4. The matched record supplies `EventCode`, `UMask`, counter constraints, and modifiers such as `CounterMask`, `Invert`, `EdgeDetect`, `AnyThread`, and `PEBS`.
5. Perf programs the appropriate general-purpose or fixed counter and applies `SampleAfterValue` when the event is used for sampling.

Within the data, several aliases share the same raw encoding but expose different names or descriptions. For example, some `CYCLE_ACTIVITY` pairs use the same `EventCode`, `UMask`, and `CounterMask` while preserving both older and more descriptive event names. Port events follow a regular progression over port masks `0x1` through `0x80` for ports 0 through 7.

## Dependencies

The file depends on the perf PMU events JSON schema used under `tools/perf/pmu-events`. It assumes consumers understand the field names and string-valued encodings used by the surrounding perf generation scripts.

Hardware dependencies are BroadwellX-specific PMU semantics:

- Raw event selectors such as `0x88`, `0xC4`, `0xA3`, `0xB1`, and `0xA1`.
- Unit masks that define subevents, including branch type masks, cycle-activity masks, and port masks.
- Counter constraints, including the dominant general-purpose counter set `0,1,2,3`, a small number of records restricted to counter `1` or `2`, and fixed counters 0, 1, and 2.
- PEBS availability for precise retired branch, instruction, and uop-retirement events.
- Broadwell/BroadwellX errata identifiers `BDW98`, `BDM61`, `BDM11`, and `BDM55`.

The file has no direct source-code imports. Its integration dependency is naming and schema compatibility with the perf event table generator and downstream perf command parsing.

## Integration Points

The primary integration point is the Linux perf PMU event database for the `arch/x86/broadwellx` platform. This file contributes the `pipeline` topic/category of events that tools can show in `perf list` and use in `perf stat`, `perf record`, or other perf workflows on matching CPUs.

Important integration contracts include:

- `EventName` must remain stable because users, scripts, and metric expressions may refer to these names directly.
- Raw fields must remain parseable as strings even where they represent integers or hex values.
- Fixed-counter entries intentionally omit `EventCode` in some cases because the counter identity carries the event meaning.
- `Counter` constraints must be preserved so perf does not program an event on unsupported counters.
- `AnyThread`, `PEBS`, `CounterMask`, `Invert`, and `EdgeDetect` alter hardware programming and must be carried through generation without being treated as documentation-only fields.

This file is likely used together with sibling BroadwellX JSON files for other PMU topics and with architecture mapping metadata that selects `broadwellx` event tables for the appropriate CPU model.

## Risks

The highest risk is silent measurement drift from incorrect raw encodings or modifiers. Many records share `EventCode` values and differ only by `UMask`, `CounterMask`, `Invert`, or `AnyThread`; a small typo can produce a valid but semantically wrong perf event.

Alias-style entries create maintenance risk because multiple names may map to the same raw event. Updating one description or encoding without updating its paired alias can make the event table inconsistent.

Counter restrictions are significant. Most records allow `0,1,2,3`, but `INST_RETIRED.PREC_DIST` is restricted to counter `1`, several L1D cycle-activity records are restricted to counter `2`, and fixed-counter records use named fixed counters. Treating all events as general-purpose events would break scheduling or produce invalid programming.

Some entries carry errata or caveats that are easy to lose when refactoring data. Examples include `BR_INST_RETIRED.ALL_BRANCHES_PEBS`, `BR_INST_RETIRED.FAR_BRANCH`, `INST_RETIRED.ANY_P`, and `INST_RETIRED.PREC_DIST`.

Descriptions also include domain-specific warnings, such as fixed-counter overflow behavior and load-hit-prefetch caveats. These are not executable signals, but they affect user interpretation and should not be casually shortened.

## Test/Build Signals

The file is valid JSON: `jq empty sources/linux/tools/perf/pmu-events/arch/x86/broadwellx/pipeline.json` succeeds.

Structural signals from the source:

- 1,253 lines.
- 137 event records.
- 137 records with `EventName`, `BriefDescription`, `Counter`, and `SampleAfterValue`.
- 133 records with `EventCode`; the remaining entries are fixed-counter style definitions.
- 132 records with `UMask`.
- 94 records with `PublicDescription`.
- 32 records with `CounterMask`.
- 13 records with `AnyThread`.
- 13 records with `PEBS`.
- 4 records with `Errata`.
- 2 records with `EdgeDetect`.
- 6 records with `Invert`.

Useful validation checks for future edits are:

- Re-run JSON parsing after any change.
- Confirm every event object still has `EventName`, `BriefDescription`, `Counter`, and `SampleAfterValue`.
- Check that fixed-counter records remain intentional exceptions to `EventCode` presence.
- Compare event-family counts and event names before and after mechanical edits to catch accidental drops or duplicate changes.
- Build or run the perf PMU event generation tests if available in the containing kernel tree, because schema validity alone cannot prove that perf accepts all field combinations.
