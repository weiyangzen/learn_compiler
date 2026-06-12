# Research: sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/pipeline.json

## Purpose
This file defines 102 Cascadelake-X perf PMU records for pipeline behavior, retired instructions and branches, stalls, uops, machine clears, and related top-down performance ingredients. It is declarative hardware-event metadata used by perf to expose named PMU events for this CPU family.

## Important APIs/data structures
- Top-level data structure: JSON array with 102 event objects.
- Schema fields present are `EventName`, `EventCode`, `UMask`, `Counter`, `CounterMask`, `Invert`, `EdgeDetect`, `AnyThread`, `PEBS`, `Errata`, `BriefDescription`, `PublicDescription`, and `SampleAfterValue`.
- Major event families include `UOPS_EXECUTED` with 13 entries, `BR_INST_RETIRED` with 10 entries, `CPU_CLK_UNHALTED` with 9 entries, `UOPS_DISPATCHED_PORT` with 8 entries, `CYCLE_ACTIVITY` with 7 entries, `EXE_ACTIVITY` with 6 entries, and `BR_MISP_RETIRED` with 6 entries.
- Fixed-counter records appear for events such as `CPU_CLK_UNHALTED.REF_TSC`, `CPU_CLK_UNHALTED.THREAD`, and `INST_RETIRED.ANY`.
- Precise-event support is represented by `PEBS` on 14 branch and instruction records.
- Errata metadata appears on 14 branch retired records, notably `BR_INST_RETIRED.*` entries carrying `SKL091`.
- Counter qualifiers such as `CounterMask`, `Invert`, `EdgeDetect`, and `AnyThread` encode event-selector behavior beyond basic event code and umask.

## Control flow
There is no executable control flow inside the JSON. The operational flow is perf's event-data path: parse the array, generate Cascadelake-X event-table entries, match those entries to the running CPU model, and translate selected event names into PMU programming fields. At runtime, perf schedules the fixed or programmable counters, applies qualifiers such as counter masks or any-thread bits, and optionally uses PEBS-capable events where requested.

## Dependencies
- Depends on the pmu-events JSON schema and the x86 perf generator understanding all qualifier fields present in this file.
- Depends on Cascadelake-X hardware encodings for event code, umask, counter masks, PEBS capability, and fixed-counter aliases.
- Depends on event-name stability because metrics, scripts, and users may reference names such as `BR_MISP_RETIRED.ALL_BRANCHES`, `INST_RETIRED.ANY`, and `UOPS_EXECUTED.THREAD`.
- Depends on correct errata tagging so users can interpret affected events with the appropriate hardware caveats.

## Integration points
- Integrated into the Cascadelake-X PMU event map under the x86 `pmu-events` hierarchy.
- Provides base event names used by `perf list`, `perf stat`, sampling workflows, and likely neighboring derived metric formulas.
- Branch and instruction retired entries integrate with PEBS-aware perf paths when their `PEBS` field is present.
- Fixed-counter entries integrate with perf's architectural fixed counter handling, while programmable entries integrate with counter scheduling on counters `0,1,2,3`.

## Risks
- Encoding mistakes in `EventCode`, `UMask`, or selector modifiers can silently produce plausible but wrong counts.
- Narrow or incorrect `Counter` and `CounterMask` constraints can cause avoidable multiplexing, scheduling failures, or changed measurement semantics.
- PEBS and errata fields are user-significant; stale or incorrect metadata can cause users to trust precision or event behavior that the hardware does not provide.
- Alias-style branch entries such as conditional/not-taken variants need consistent descriptions and encodings, or users may see duplicated names with divergent behavior.

## Test/build signals
- `jq` should parse the file as an array with 102 objects.
- The perf PMU event generation path should preserve fixed-counter records, PEBS fields, errata annotations, and selector modifiers.
- Runtime smoke signals include `perf list` showing representative pipeline events and `perf stat -e` accepting events such as `ARITH.DIVIDER_ACTIVE`, `BR_INST_RETIRED.ALL_BRANCHES`, `CPU_CLK_UNHALTED.THREAD`, and `UOPS_EXECUTED.THREAD` on matching Cascadelake-X hardware.
