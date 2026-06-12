# Research: sources/linux/tools/perf/pmu-events/arch/x86/emeraldrapids/frontend.json

## Purpose

This file defines Emerald Rapids core PMU events for frontend behavior. It covers branch-address-clear resteers, decode stalls, DSB-to-MITE transition penalties, precise frontend-retired latency and miss classes, instruction-cache stalls, IDQ source delivery, IDQ bubbles, and uops-not-delivered conditions.

The file contains 43 event descriptors. Its main event families are `BACLEARS`, `DECODE`, `DSB2MITE_SWITCHES`, `FRONTEND_RETIRED`, `ICACHE_DATA`, `ICACHE_TAG`, `IDQ`, `IDQ_BUBBLES`, and `IDQ_UOPS_NOT_DELIVERED`.

## Important APIs/Data Structures

Each top-level object is a raw perf event descriptor. Important fields are:

- `EventName`: frontend event name exposed to perf users.
- `EventCode` and `UMask`: base hardware selector and unit mask.
- `Counter`: valid counter list. Some events are constrained to counters `0,1,2,3`; many precise retired events allow `0,1,2,3,4,5,6,7`.
- `CounterMask`: threshold-style counting for selected cycle or delivery events.
- `EdgeDetect` and `Invert`: present on a small number of IDQ-related events to express edge or inverted counter behavior.
- `MSRIndex` and `MSRValue`: used by 19 `FRONTEND_RETIRED.*` events to program precise distribution or latency selectors through MSR `0x3F7`.
- `SampleAfterValue`: default sample period.
- `BriefDescription` and optional `PublicDescription`: event documentation shown by perf.

Important subgroups include:

- Resteer/decode events: `BACLEARS.ANY`, `DECODE.LCP`, and `DECODE.MS_BUSY`.
- DSB/MITE transition event: `DSB2MITE_SWITCHES.PENALTY_CYCLES`.
- Precise frontend retired classes: DSB miss, iTLB miss, L1I/L2 misses, STLB miss, unknown branch, microcode flows, and latency thresholds from 1 through 512 cycles.
- Instruction cache stall events: `ICACHE_DATA.*` and `ICACHE_TAG.*`.
- IDQ source and delivery events: DSB, MITE, and MS uops/cycles plus bubble and not-delivered cycle classes.

## Control Flow

The file is declarative. Runtime behavior is:

1. Perf selects the Emerald Rapids frontend table for the CPU model.
2. A frontend event name is resolved to selector metadata.
3. If `MSRIndex`/`MSRValue` is present, perf must program the associated MSR selector in addition to the event code and umask.
4. Counter mask, invert, and edge settings refine the programmed event.
5. Counts or samples feed direct user output or frontend/topdown metrics.

The `FRONTEND_RETIRED.*` family has an implicit selector flow: many entries share `EventCode` `0xc6` and `UMask` `0x1`, with `MSRValue` distinguishing the precise retired condition being sampled or counted.

## Dependencies

These entries depend on Emerald Rapids PMU semantics for frontend event encodings and the precise-distribution MSR at `0x3F7`. They also depend on perf and the kernel PMU driver supporting MSR-backed event selection, counter constraints, counter masks, edge detect, and invert metadata.

The descriptions depend on Intel frontend terminology: DSB as decoded uop cache, MITE as the legacy decode path, IDQ as the instruction decode queue, BPU for branch prediction, ILD for instruction length decoding, and frontend starvation/bubble-slot definitions used by topdown metrics.

## Integration Points

This file integrates with:

- `perf list` frontend event discovery.
- Direct `perf stat -e` measurements for fetch/decode, instruction-cache, and IDQ behavior.
- Precise sampling workflows using `FRONTEND_RETIRED.*` events.
- `emr-metrics.json` topdown metrics such as frontend bound, fetch latency, fetch bandwidth, DSB, MITE, branch resteers, LCP, ITLB misses, ICACHE misses, microcode sequencer, and frontend unknown branch metrics.

Because many topdown formulas separate frontend bandwidth from frontend latency, this event file is a major raw-data source for user-facing bottleneck reports.

## Risks

The MSR-selected `FRONTEND_RETIRED.*` events are high risk for encoding mistakes because multiple event names share the same event code and umask. A wrong `MSRValue` can produce a valid count for the wrong frontend condition.

Counter constraints matter. Some events are limited to counters `0,1,2,3`, while precise retired events list all programmable counters. If the metadata is wrong, perf scheduling may fail or produce invalid multiplexing.

Latency-threshold events are easy to misinterpret as total stall cycles. They count retired instructions associated with frontend starvation intervals, not necessarily a direct sum of cycles.

IDQ events using `CounterMask`, `Invert`, or `EdgeDetect` are sensitive to exact programming semantics. Small metadata changes can invert the meaning of a metric.

## Test/Build Signals

Useful validation signals for this file are:

- JSON and pmu-events generation succeed without schema errors.
- `perf list` shows the 43 frontend events, including the `FRONTEND_RETIRED.*` threshold variants.
- Encoding checks verify shared `EventCode`/`UMask` plus distinct `MSRValue` behavior for precise frontend-retired events.
- Representative `perf stat` runs can collect IDQ, ICACHE, DSB/MITE, and BACLEARS events.
- Frontend-related metrics from `emr-metrics.json` resolve all raw event references and behave consistently under frontend-bound workloads.
