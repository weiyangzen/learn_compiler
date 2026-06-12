# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwellx/other.json

## Purpose

This file defines a small set of BroadwellX miscellaneous raw PMU events for perf. It contains 4 records covering privilege-level cycle accounting and split-lock/uncacheable-lock duration. These events do not fit cleanly into the cache, memory, floating-point, or front-end files, but they remain part of the BroadwellX event map.

## Important APIs/data structures

Each record is a standard raw event descriptor:

- `EventName`: `CPL_CYCLES.RING0`, `CPL_CYCLES.RING0_TRANS`, `CPL_CYCLES.RING123`, or `LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION`.
- `EventCode` and `UMask`: raw event encoding.
- `Counter`: allowed programmable counters.
- `CounterMask`: used by selected events to turn raw events into qualified cycle counts.
- `EdgeDetect`: present for the transition-style privilege-level event.
- `SampleAfterValue`: default sampling period.
- `BriefDescription` and `PublicDescription`: user-facing descriptions.

## Control flow

There is no executable control flow. perf maps selected event names to raw encoding fields and programs the BroadwellX PMU. The `CPL_CYCLES` records measure cycles in kernel/user privilege classes or transitions, while the lock event measures time spent handling a specific costly lock condition.

## Dependencies

The records depend on BroadwellX core PMU support for CPL cycle and lock-cycle event encodings. The `EdgeDetect` and `CounterMask` fields depend on perf correctly translating descriptor metadata into x86 event attributes. Any derived use depends on other files referencing these event names, though this file is primarily a direct event catalog.

## Integration points

The file integrates with the same pmu-events generation path as the larger BroadwellX event files. It is exposed through `perf list` and direct `perf stat -e` or sampling selection. These events can support OS/runtime analysis, lock-contention diagnosis, and privilege-level performance breakdowns.

## Risks

Small miscellaneous files are easy to overlook during schema or naming updates. The `CPL_CYCLES` events use related names with different semantics, so confusing ring classes or transition behavior can lead to wrong OS/user attribution. The split-lock event is workload-specific and may be rare; tests may see zero counts even when the event is correctly encoded.

## Test/build signals

The file should parse as JSON with exactly 4 event records. Static validation should confirm all records have event names, encodings, counters, and sample periods. The perf pmu-events build should include the events without warnings. Runtime smoke tests can check `perf list` visibility and use `perf stat -e CPL_CYCLES.RING0,CPL_CYCLES.RING123` on BroadwellX hardware to confirm events can be scheduled.
