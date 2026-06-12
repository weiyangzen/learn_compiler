# Research: sources/linux/tools/perf/pmu-events/arch/x86/arrowlake/frontend.json

## Purpose

`frontend.json` defines Arrow Lake frontend PMU events for Linux `perf`. It covers branch-address clears, decode restrictions, DSB-to-MITE transitions, instruction-cache events, IDQ delivery/bubbles, microcode-sequencer decode, and frontend-retired attribution events used by top-down analysis.

The file is a JSON array of 82 event descriptors.

## Important APIs and Data Structures

The event objects use standard perf PMU event fields:

- `EventName`: public name, including `BACLEARS.*`, `DECODE.*`, `FRONTEND_RETIRED.*`, `ICACHE.*`, `IDQ.*`, `IDQ_BUBBLES.*`, and `MS_DECODED.*`.
- `EventCode` and `UMask`: raw PMU event selectors.
- `Unit`: `cpu_core`, `cpu_atom`, or `cpu_lowpower`.
- `Counter`: allowed counter set for each event.
- `MSRIndex` and `MSRValue`: present on 20 frontend-retired/source style events that need additional filter programming.
- `CounterMask`: present on 10 cycle-threshold events.
- `EdgeDetect` and `Invert`: present on a small number of IDQ bubble events where the event is defined by edge or inverted threshold behavior.
- `Deprecated`: marks `IDQ_BUBBLES.CYCLES_0_UOPS_DELIV.CORE` as a deprecated compatibility event.
- `BriefDescription`, `PublicDescription`, and `SampleAfterValue`: metadata used for listings and sampling defaults.

The largest family is `FRONTEND_RETIRED`, with 38 entries. Other families include `BACLEARS`, `ICACHE`, `IDQ`, `IDQ_BUBBLES`, and `FRONTEND_RETIRED_SOURCE`.

## Control Flow

There is no executable flow in the file. Perf interprets it as follows:

1. The pmu-events generator reads the JSON and emits event metadata for Arrow Lake.
2. Runtime event lookup selects a descriptor by event name and unit.
3. Perf programs PMU selectors and optional MSR filters.
4. Frontend-retired events can attribute retired instructions to earlier frontend conditions such as DSB misses, ITLB misses, branch resteers, decode limits, and microcode flow.
5. IDQ and ICACHE events expose direct frontend delivery, miss, and stall signals.

This split is important: some events count direct frontend activity or cycles, while `FRONTEND_RETIRED.*` events count retired instructions tagged with a frontend cause.

## Dependencies

The file depends on perf's PMU JSON schema, x86 hybrid PMU support, and support for events that require `MSRIndex`/`MSRValue`. It also depends on the hardware-defined meanings of DSB, MITE, IDQ, BACLEAR, and frontend-retired tagging on Arrow Lake.

Top-down frontend metrics can depend on this table, especially groups that classify fetch latency, fetch bandwidth, icache misses, itlb misses, branch resteers, DSB misses, MITE, and microcode-sequencer behavior.

## Integration Points

The table integrates with perf event listing and stat/sampling workflows. It is also an input to Arrow Lake top-down metric groups that need frontend bottleneck evidence.

`FRONTEND_RETIRED.*` entries integrate with precise distribution or filtered frontend-retired mechanisms through `MSRIndex` `0x3F7` on many `cpu_core` records. IDQ bubble entries integrate with threshold-style PMU programming through `CounterMask`, `Invert`, and `EdgeDetect`.

Hybrid integration is again essential: atom and low-power units use frontend event names and selectors that do not always match core events, even when the public event name is shared.

## Risks

Frontend event names can be semantically close while counting different scopes. For example, BACLEAR events count branch-prediction resteers, IDQ events count delivery behavior, and frontend-retired events attribute retired instructions to prior frontend limitations. Mixing these in metrics can double-count or misclassify stalls.

MSR-filtered frontend-retired events are sensitive to `MSRValue` correctness. A typo may still parse but select the wrong precise distribution tag.

Deprecated aliases must remain stable for compatibility, but new metrics should avoid relying on deprecated names.

Unit-specific descriptions can differ. In this file, atom and low-power decode-width wording differs from core behavior, so generic descriptions or collapsed events would be misleading.

## Test and Build Signals

Useful signals include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/arrowlake/frontend.json` reports 82 entries.
- The table has 67 unique event names across `cpu_core`, `cpu_atom`, and `cpu_lowpower`.
- Special fields appear as expected: 20 `MSRIndex` entries, 10 `CounterMask` entries, 2 `EdgeDetect` entries, and 1 `Invert` entry.
- Exactly one entry is marked deprecated.
- Perf event generation should parse all optional fields and preserve unit-specific duplicates.
- Runtime smoke checks on matching hardware would resolve representative events such as `BACLEARS.ANY`, `FRONTEND_RETIRED.DSB_MISS`, `ICACHE.MISSES`, and `IDQ_BUBBLES.CORE`.
