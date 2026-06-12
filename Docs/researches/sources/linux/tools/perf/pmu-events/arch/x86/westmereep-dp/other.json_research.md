# Research: sources/linux/tools/perf/pmu-events/arch/x86/westmereep-dp/other.json

## Purpose

This file defines 23 miscellaneous Westmere-EP DP PMU events that do not fit cleanly into the cache, frontend, pipeline, or virtual-memory groups. The events cover segment-register behavior, I/O transactions, load-dispatch paths, store-buffer drain stalls, snoop queue activity, and super-queue stalls.

## Important APIs/Data Structures

The file is a JSON array of event objects. Standard fields include `BriefDescription`, `Counter`, `EventCode`, `EventName`, `SampleAfterValue`, and `UMask`; several `SNOOPQ_REQUESTS_OUTSTANDING.*_NOT_EMPTY` entries also include `CounterMask`.

## Control Flow

There is no executable control flow. Consumers enumerate the array and map symbolic event names such as `LOAD_DISPATCH.MOB`, `SNOOP_RESPONSE.HITM`, and `SQ_FULL_STALL_CYCLES` to raw counter programming fields.

## Dependencies

The entries depend on Westmere-EP DP PMU encodings for miscellaneous core and coherency events. Most events can use generic counters `0,1,2,3`, while outstanding snoop-queue events are constrained to counter `0`.

## Integration Points

These events support perf analysis of memory-ordering stalls, snoop/coherency behavior, segment rename stalls, and load dispatch. They fill gaps left by the more specialized memory and pipeline tables.

## Risks

Counter restrictions are important for the `SNOOPQ_REQUESTS_OUTSTANDING.*` entries; scheduling them on other counters would fail or count incorrectly. The `CounterMask` variants measure queued cycles rather than raw request counts, so consumers and reports should not mix them with request-count events.

## Test/Build Signals

Useful checks are JSON parse success, 23 total entries, preservation of counter `0` constraints for outstanding snoop requests, and retention of `CounterMask: 1` on the `_NOT_EMPTY` events. Perf listing should expose both request-count and queued-cycle names distinctly.
