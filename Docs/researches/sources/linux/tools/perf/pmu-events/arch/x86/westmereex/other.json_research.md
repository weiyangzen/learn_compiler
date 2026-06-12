# Research: sources/linux/tools/perf/pmu-events/arch/x86/westmereex/other.json

## Purpose

This file collects Westmere-EX PMU aliases that do not fit cleanly into the cache, memory, virtual-memory, frontend, floating-point, or pipeline category files. It contains 23 records covering segment rename activity, I/O transactions, load dispatch and blocking behavior, partial address aliasing, store-buffer drain stalls, snoop queue requests, outstanding snoop queue occupancy, and snoop responses.

## Important APIs/Data Structures

The file is a JSON array of pmu-events records. Important fields include:

- `EventName`: aliases such as `ES_REG_RENAMES`, `IO_TRANSACTIONS`, `LOAD_BLOCK.OVERLAP_STORE`, `LOAD_DISPATCH.ANY`, `PARTIAL_ADDRESS_ALIAS`, `SB_DRAIN.ANY`, and `SNOOPQ_REQUESTS_OUTSTANDING.DATA_NOT_EMPTY`.
- `EventCode` and `UMask`: raw event selector and mask.
- `Counter`: most records allow generic counters `0,1,2,3`; outstanding snoop queue records are constrained to counter `0`.
- `CounterMask`: used by `SNOOPQ_REQUESTS_OUTSTANDING.*_NOT_EMPTY` to express threshold/not-empty counting.
- `SampleAfterValue` and `BriefDescription`: sampling hint and user-facing text.

## Control Flow

There is no executable control flow. The file is consumed as static metadata by the perf pmu-events generator. The records are organized roughly by miscellaneous execution/memory-ordering behavior followed by snoop queue request and response families.

## Dependencies

The data depends on Westmere-EX PMU semantics for load dispatch, snoop queue, store buffer, and segmentation-related events. Counter-mask behavior depends on the perf PMU parser preserving `CounterMask` into generated event encodings.

## Integration Points

These events integrate into the same generated Westmere-EX event namespace as the other category JSON files. They are likely used in conjunction with `memory.json` and `cache.json` when analyzing coherence/snoop behavior, and with `pipeline.json` when analyzing stalls and dispatch issues.

## Risks

The category name `other` can hide important specialized semantics. Events such as outstanding snoop queue occupancy rely on counter masks and counter restrictions; losing those fields changes the event from an occupancy predicate into a different count. Some descriptions are terse, so users may need CPU manual context to interpret them correctly.

## Test/Build Signals

Validation should cover JSON syntax, unique event names, required fields, and preservation of `CounterMask` on the three `*_NOT_EMPTY` records. Generated perf output should resolve representative aliases from each subfamily, including `LOAD_DISPATCH.ANY` and `SNOOP_RESPONSE.HITM`.
