# Research: sources/linux/tools/perf/pmu-events/arch/x86/nehalemep/frontend.json

## Purpose

This file defines a small set of Nehalem EP frontend decode events for perf. It tracks decoded macro-instructions, decoded macro-fusion instances, and decoded two-uop instructions.

The file contains three event records.

## Important APIs/Data Structures

Each object in the JSON array contains:

- `EventName`: `MACRO_INSTS.DECODED`, `MACRO_INSTS.FUSIONS_DECODED`, or `TWO_UOP_INSTS_DECODED`.
- `EventCode` and `UMask`: PMU selector and subevent mask.
- `Counter`: eligible counters.
- `SampleAfterValue`: default sampling period.
- `BriefDescription`: short user-facing semantics.

These events all describe frontend decode output rather than backend execution or retirement.

## Control Flow

There is no executable control flow. The perf event generator parses the three entries and emits Nehalem EP aliases. At runtime, perf programs the core PMU with the matching event selector when a user requests one of the frontend aliases.

## Dependencies

The file depends on perf's pmu-events schema, Nehalem EP CPU matching, and the core PMU counter metadata. It also depends on the hardware frontend decode event definitions for macro instruction and two-uop instruction counting.

## Integration Points

The events integrate with `perf list`, `perf stat`, and frontend/compiler-analysis workflows that need decode counts or macro-fusion observations. They may be compared with retired instruction or uop events from other Nehalem EP event files to reason about frontend expansion and fusion behavior.

## Risks

The small event set is easy to overlook in metrics that model frontend behavior. Decode counts are not the same as retired instruction counts, so speculative or flushed work can affect interpretation. Macro-fusion behavior is dependent on instruction mix and frontend rules, not just compiler output.

## Test/Build Signals

Validation should include JSON parsing and generated aliases for all three events. Runtime smoke tests can run `perf stat` with `MACRO_INSTS.DECODED` and `TWO_UOP_INSTS_DECODED` on Nehalem EP hardware and compare that event selection succeeds without counter scheduling errors.
