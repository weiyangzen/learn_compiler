# Research: sources/llvm-project/llvm/include/llvm/IR/PassTimingInfo.h

Source group: `group-006216-c3638583c681`
Grouped report: `Docs/researches/groups/group-006216-c3638583c681_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/PassTimingInfo.h`
Purpose: timing support for both legacy and new pass managers, with the new PM using pass-instrumentation callbacks.

- Important symbols: global flags `TimePassesIsEnabled` and `TimePassesPerRun`, `reportAndResetTimings`, legacy `getPassTimer`, and `TimePassesHandler`.
- `TimePassesHandler` groups timers into “pass” and “analysis” timer groups, stores per-pass vectors of timers in `TimingData`, tracks nested active timer stacks, and can print/reset results to a configurable `raw_ostream`.
- Integration role: `registerCallbacks(PassInstrumentationCallbacks &)` connects timing directly into the new PM lifecycle; legacy PM uses `getPassTimer`.
- Dependencies: `Timer`, `NamedRegionTimer`, `PassInstrumentationCallbacks`, `StringMap`, `SmallVector`.
- Risks: nested passes/analyses require correct stack discipline; `TimePassesPerRun` changes aggregation semantics materially, so tooling that consumes reports must know which mode ran.
- Study notes: this header exposes the timing API surface only; actual callback bodies and printing logic are implemented elsewhere, but the data model shows timing is pass-name keyed rather than pass-instance keyed unless per-run mode is enabled.
