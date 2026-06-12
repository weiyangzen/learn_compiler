# Research: sources/linux/tools/perf/pmu-events/arch/x86/westmereep-sp/other.json

## Purpose

This file defines 23 miscellaneous Westmere-EP SP PMU events. It covers segment renames and stalls, I/O transactions, load-dispatch behavior, partial-address aliasing, store-buffer drain cycles, snoop queue requests/responses, and super-queue full stalls.

## Important APIs/Data Structures

The file is a JSON array using `BriefDescription`, `Counter`, `EventCode`, `EventName`, `SampleAfterValue`, and `UMask`. `CounterMask` appears on the `SNOOPQ_REQUESTS_OUTSTANDING.*_NOT_EMPTY` events, which measure queued cycles.

## Control Flow

There is no executable control flow. Consumers enumerate the event table and map names such as `LOAD_BLOCK.OVERLAP_STORE`, `SB_DRAIN.ANY`, and `SNOOP_RESPONSE.HITM` to their raw PMU fields.

## Dependencies

The data depends on Westmere-EP SP core, memory-ordering, and coherency PMU encodings. Most entries allow counters `0,1,2,3`; outstanding snoop-queue events are constrained to counter `0`.

## Integration Points

These miscellaneous events fill analysis gaps around coherence and memory-order stalls that are not covered by cache, memory, pipeline, or TLB tables. They can be selected by perf named-event lookup for SP systems.

## Risks

The main semantic risk is confusing outstanding request counts with `_NOT_EMPTY` cycle counts because they share event codes and masks but differ by `CounterMask`. Counter `0` constraints on outstanding snoop events also need to survive generation.

## Test/Build Signals

Validation should confirm 23 entries, correct `CounterMask: 1` on queued-cycle snoop events, and counter `0` restrictions on `SNOOPQ_REQUESTS_OUTSTANDING.*`. Perf list output should show both snoop request and snoop response families.
