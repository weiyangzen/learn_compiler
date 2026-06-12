# Research: sources/linux/tools/perf/pmu-events/arch/x86/jaketown/other.json

## Purpose

This file defines a small set of Jaketown PMU events that do not fit cleanly into the larger memory, pipeline, or uncore-cache categories. It contains five core PMU event records for privilege-level cycle accounting, hardware prefetch requests that miss L1D, and lock-related cycles.

The file is declarative metadata for perf. It supplies event names, encodings, counter constraints, and sampling periods used by downstream PMU event tooling.

## Important APIs/data structures

The top-level structure is a JSON array of event objects. The five `EventName` values are:

- `CPL_CYCLES.RING0`
- `CPL_CYCLES.RING0_TRANS`
- `CPL_CYCLES.RING123`
- `HW_PRE_REQ.DL1_MISS`
- `LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION`

Important fields include:

- `EventCode` and `UMask`: raw PMU encoding values.
- `Counter`: all entries allow counters `0,1,2,3`.
- `CounterMask` and `EdgeDetect`: used only by `CPL_CYCLES.RING0_TRANS` to count transitions/intervals rather than plain cycles.
- `SampleAfterValue`: sampling period hints.
- `BriefDescription`: user-facing summary of what the event measures.

## Control flow

There is no runtime control flow in this file. The data-driven path is:

1. Perf tooling reads each JSON object as an event alias.
2. A selected alias programs the core PMU using `EventCode`, `UMask`, and any additional qualifier fields.
3. `CPL_CYCLES.RING0_TRANS` additionally relies on edge-detect and counter-mask behavior to count halt-separated ring-0 intervals.

## Dependencies

The file depends on the common perf PMU event schema and on Jaketown hardware definitions for CPL cycle, hardware prefetch request, and lock-cycle encodings. `CounterMask` and `EdgeDetect` require downstream code that understands event qualifiers, not just event code and umask pairs.

## Integration points

These events complement the larger Jaketown event files. `CPL_CYCLES` entries support OS/user privilege breakdowns, `HW_PRE_REQ.DL1_MISS` can support prefetch and cache analysis, and `LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION` can support lock contention or system-level diagnostics.

The companion metric group map includes names such as `OS`, `Prefetches`, and `LockCont`, which are likely presentation groups for these kinds of events.

## Risks

Because this file is small, each record carries a distinct semantic role. A malformed qualifier on `CPL_CYCLES.RING0_TRANS` would change the event from interval counting to ordinary cycle counting. The `HW_PRE_REQ.DL1_MISS` description is truncated and ends with an incomplete phrase, so user help may be less clear than the hardware behavior.

Another risk is overgeneralizing these events as miscellaneous and omitting them from metrics. They cover important OS, prefetch, and lock cases even though they are not in larger category files.

## Test/build signals

The file parses as valid JSON with `jq empty` and contains five event records. Useful validation signals include PMU event table generation without schema warnings, preservation of `CounterMask`/`EdgeDetect` on `CPL_CYCLES.RING0_TRANS`, and visible perf aliases for all five event names.
