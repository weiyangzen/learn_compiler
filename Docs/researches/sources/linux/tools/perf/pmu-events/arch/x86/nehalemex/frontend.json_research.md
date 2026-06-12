# Research: sources/linux/tools/perf/pmu-events/arch/x86/nehalemex/frontend.json

## Purpose

`frontend.json` defines 3 Nehalem EX frontend decode events for perf. It covers decoded macro instructions, decoded macro-fused instructions, and decoded two-uop instructions.

The file provides a compact set of aliases for front-end decode throughput and instruction fusion analysis.

## Important APIs and Data Structures

The file is a JSON array of event dictionaries with `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, and `SampleAfterValue`.

The three event names are `MACRO_INSTS.DECODED`, `MACRO_INSTS.FUSIONS_DECODED`, and `TWO_UOP_INSTS_DECODED`. All entries list counters `0,1,2,3` and sample-after value `2000000`.

## Control Flow

There is no executable control flow. Perf generation reads the JSON and creates three named event aliases. Runtime collection programs the event code and unit mask for the selected decode event on a generic counter.

No entry has PEBS, MSR filters, edge detection, or counter-mask modifiers.

## Dependencies

The file depends on Nehalem EX frontend event encodings and the core PMU's generic programmable counters. It also depends on perf's standard alias generation for simple event-code/unit-mask records.

It complements `pipeline.json`, which has broader instruction decode, issue, execution, and retirement events used to relate decode activity to downstream pipeline behavior.

## Integration Points

The aliases integrate with `perf stat` when investigating decode bandwidth, macro-fusion effectiveness, and two-uop decode frequency.

They are useful alongside `INST_RETIRED.*`, `UOPS_DECODED.*`, and `UOPS_RETIRED.*` from the pipeline table to compare decoded instruction forms with issued and retired work.

## Risks

The file is small, so any missing or malformed entry removes a large fraction of Nehalem EX frontend coverage. Because there are no PEBS or MSR fields, the main correctness risks are event code, unit mask, and name drift.

The decoded instruction counts should not be confused with retired instruction counts; frontend events can include work later squashed by branch misprediction or machine clears.

## Test and Build Signals

Useful checks include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/nehalemex/frontend.json` reports 3 entries.
- The expected aliases are `MACRO_INSTS.DECODED`, `MACRO_INSTS.FUSIONS_DECODED`, and `TWO_UOP_INSTS_DECODED`.
- Every entry has counters `0,1,2,3`.
- No entry should require `PEBS`, `MSRIndex`, or `MSRValue`.
- Perf generation should expose all three aliases through the Nehalem EX event map.
