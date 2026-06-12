# Research: sources/linux/tools/perf/pmu-events/arch/x86/lunarlake/frontend.json

## Purpose

This file defines Lunar Lake frontend PMU events for Linux `perf` under the x86 `pmu-events` data set. It is a JSON array of event descriptors rather than executable code. The events describe frontend behavior for both `cpu_atom` and `cpu_core` PMU units, including branch resteers, decode restrictions, decoded-stream-buffer activity, instruction-cache stalls, instruction queue delivery, microcode sequencing, and retired-instruction attribution for frontend latency sources.

The file contains 68 event objects. It is split across hybrid-core units: 25 entries target `cpu_atom`, and 43 entries target `cpu_core`. Some logical event names appear for both units with different encodings or meanings, so consumers must treat `EventName` together with `Unit`, not as a globally unique key.

## Important APIs/Data Structures

Each array element is a perf event descriptor. The common fields are:

- `EventName`: symbolic perf event name, such as `BACLEARS.ANY`, `FRONTEND_RETIRED.L1I_MISS`, or `IDQ.DSB_UOPS`.
- `EventCode` and `UMask`: hardware selector values used to program the PMU.
- `Unit`: PMU namespace, either `cpu_atom` or `cpu_core`.
- `Counter`: allowed programmable counter indexes.
- `BriefDescription` and sometimes `PublicDescription`: human-facing event documentation.
- `SampleAfterValue`: default sampling period guidance.

Several optional fields carry special programming semantics:

- `MSRIndex` and `MSRValue` appear on many `cpu_core` `FRONTEND_RETIRED.*` events to select PEBS/PDIST-style frontend-retired categories through MSR `0x3F7`.
- `CounterMask`, `EdgeDetect`, and `Invert` appear on cycle/period style events, especially `IDQ.*`, `IDQ_BUBBLES.*`, and `ICACHE_DATA.STALL_PERIODS`.
- `Deprecated` is present on `IDQ_BUBBLES.CYCLES_0_UOPS_DELIV.CORE`, signaling that tooling may need to hide or deprioritize the alias.

Major event families in this file are:

- `BACLEARS.*`: branch address clears and unknown-branch resteers. `cpu_atom` subdivides by branch type; `cpu_core` defines `BACLEARS.ANY` for unknown branches.
- `DECODE.*` and `DECODE_RESTRICTION.*`: length-changing-prefix stalls, microcode sequencer busy cycles, and predecode wrong-length restrictions.
- `DSB2MITE_SWITCHES.*`: DSB-to-MITE transition penalty cycles.
- `FRONTEND_RETIRED.*`: retired instructions tagged with frontend causes, including DSB misses, ITLB/L1I/L2 misses, latency thresholds, microcode flows, unknown branches, and atom frontend-bound tags.
- `FRONTEND_RETIRED_SOURCE.*`: atom source attribution for instruction-cache and ITLB/STLB outcomes.
- `ICACHE*`: atom instruction-cache accesses/hits/misses and core instruction-cache data/tag stalls.
- `IDQ.*` and `IDQ_BUBBLES.*`: core instruction delivery source, cycles, switches, and frontend bubble accounting.
- `MS_DECODED.*`: atom microcode/nano-code decoding activity.

## Control Flow

There is no runtime control flow in the file itself. The implicit data flow is:

1. The perf PMU event table generator reads the JSON array.
2. Each object is converted into an event definition scoped by `Unit`.
3. At runtime, `perf stat`, `perf record`, or metric evaluation resolves a symbolic event name against the active PMU unit.
4. The perf event parser combines base fields such as `EventCode`, `UMask`, `CounterMask`, `EdgeDetect`, `Invert`, `MSRIndex`, and `MSRValue` into the hardware event encoding.
5. Higher-level metrics can reference these events by names such as `cpu_core@IDQ.DSB_UOPS@` or `cpu_atom@BACLEARS.ANY@`.

The only branching behavior is in consumers: they must select the correct object for a requested PMU unit and apply optional fields only when present.

## Dependencies

This file depends on perf's PMU event JSON schema and expression/event parser conventions. The event names are consumed by Lunar Lake metric definitions, including frontend-related metrics in `lnl-metrics.json`.

Within the listed subset, important cross-file references include:

- `lnl-metrics.json` references `cpu_atom@BACLEARS.ANY@` for branch-mispredict-to-unknown-branch ratios.
- `lnl-metrics.json` references core frontend events such as `FRONTEND_RETIRED.L1I_MISS`, `FRONTEND_RETIRED.L2_MISS`, `FRONTEND_RETIRED.ITLB_MISS`, `FRONTEND_RETIRED.STLB_MISS`, `FRONTEND_RETIRED.ANY_DSB_MISS`, and `FRONTEND_RETIRED.MS_FLOWS`.
- `lnl-metrics.json` uses `IDQ.DSB_UOPS`, `IDQ.MITE_UOPS`, `IDQ_BUBBLES.STARVATION_CYCLES`, `IDQ_BUBBLES.FETCH_LATENCY`, `DSB2MITE_SWITCHES.PENALTY_CYCLES`, `ICACHE_DATA.STALLS`, and `ICACHE_TAG.STALLS` to build frontend topdown metrics.

The file also implicitly depends on hardware-specific Lunar Lake PMU encodings. The JSON does not define those semantics independently; it records them for perf.

## Integration Points

The primary integration point is the perf pmu-events build pipeline, which turns architecture event JSON into lookup tables. The `Unit` field integrates with hybrid PMU naming: atom and core PMUs may expose the same high-level metric group but require different raw events.

The file also integrates with topdown metrics in `lnl-metrics.json`. For example, core metrics for DSB coverage, DSB switch cost, MITE/DSB fetch bandwidth, microcode sequencer cost, instruction-cache misses, and ITLB misses rely on frontend events from this file. Atom metrics primarily consume topdown synthetic events, but atom-specific frontend events such as `BACLEARS.*`, `FRONTEND_RETIRED.*`, `ICACHE.*`, and `MS_DECODED.*` provide raw event coverage for direct profiling and some informational ratios.

Tooling that displays event descriptions integrates through `BriefDescription` and `PublicDescription`; sampling tools use `SampleAfterValue`; event scheduling uses `Counter`.

## Risks

The largest correctness risk is name collision across units. `BACLEARS.ANY` and `FRONTEND_RETIRED.ITLB_MISS` exist with different unit-specific encodings, so any consumer that keys only on `EventName` can select the wrong event.

MSR-qualified `FRONTEND_RETIRED.*` events require both `EventCode`/`UMask` and `MSRIndex`/`MSRValue`. Dropping the MSR fields would collapse distinct frontend-retired classifications into the same raw selector.

Counter-mask and edge/invert semantics are easy to mishandle. Events such as `IDQ.DSB_CYCLES_ANY`, `IDQ.MS_SWITCHES`, `ICACHE_DATA.STALL_PERIODS`, and `IDQ_BUBBLES.CYCLES_FE_WAS_OK` rely on these modifiers to count cycles, transitions, or inverted conditions rather than plain occurrences.

Descriptions mix architectural shorthand with hardware-specific terms such as DSB, MITE, BACLEAR, PDIST, and MS flows. Reports or UIs that simplify these terms may mislead users about whether the event counts cycles, retired instructions, uops, switches, or sampled tags.

## Test/Build Signals

The file parses as valid JSON and contains 68 event objects. A schema scan found the expected keys: `BriefDescription`, `Counter`, `CounterMask`, `Deprecated`, `EdgeDetect`, `EventCode`, `EventName`, `Invert`, `MSRIndex`, `MSRValue`, `PublicDescription`, `SampleAfterValue`, `UMask`, and `Unit`.

Distribution by unit is 25 `cpu_atom` entries and 43 `cpu_core` entries. Event-family counts are: 6 `BACLEARS`, 2 `DECODE`, 1 `DECODE_RESTRICTION`, 1 `DSB2MITE_SWITCHES`, 29 `FRONTEND_RETIRED`, 4 `FRONTEND_RETIRED_SOURCE`, 3 `ICACHE`, 2 `ICACHE_DATA`, 3 `ICACHE_TAG`, 9 `IDQ`, 5 `IDQ_BUBBLES`, and 3 `MS_DECODED`.

Useful validation commands for this file are:

```sh
jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/lunarlake/frontend.json
jq -r '.[].Unit' sources/linux/tools/perf/pmu-events/arch/x86/lunarlake/frontend.json | sort | uniq -c
jq -r '.[].EventName' sources/linux/tools/perf/pmu-events/arch/x86/lunarlake/frontend.json | sed 's/\\..*//' | sort | uniq -c
```
