# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power10/translation.json

## Purpose

This file defines three Power10 raw events related to store completion and store interaction with the memory hierarchy: store forwarding, store completion from the second-level store queue, and store L1 misses. Despite the file name, the listed records are store-path events rather than broad address-translation counters.

## Important APIs/Data Structures

The JSON array contains three event objects, each with `EventCode`, `EventName`, and `BriefDescription`:

- `PM_ST_FWD` with event code `0x20018`, counting finished store forwards.
- `PM_ST_CMPL` with event code `0x200F0`, counting stores completed from the second-level store queue and documenting many excluded operations.
- `PM_ST_MISS_L1` with event code `0x300F0`, counting stores that missed L1.

There are no metric fields, public descriptions, or grouping fields.

## Control Flow

The file has no control flow. Perf consumes it as three raw event aliases. Once registered, the events can be collected directly or referenced by derived metrics. In the listed Power10 metrics, `PM_ST_MISS_L1` is used in `L1_ST_MISS_RATE`, and store-related pipeline events are used for store stall CPI metrics.

## Dependencies

The file depends on Power10 PMU event support for the three event codes. `PM_ST_CMPL` also depends on a precise semantic boundary: it includes regular stores, `stcx`, and cache-inhibited stores, while excluding a long list of synchronization, translation, atomic, cache-management, and messaging operations described in the record.

## Integration Points

The primary integration point is perf's event alias catalog for Power10. `PM_ST_MISS_L1` integrates with derived store miss rate metrics, while `PM_ST_FWD` and `PM_ST_CMPL` provide direct observability into store-forwarding and store completion behavior. These events complement pipeline store-stall counters rather than replacing them.

## Risks

The file name can create classification risk because the content is store-focused, not a general translation event table. `PM_ST_CMPL` has a complex inclusion/exclusion contract; shortening or losing that description would make the event easier to misuse. With only three entries, accidental deletion or rename would be small in file diff size but visible to perf users and metrics depending on `PM_ST_MISS_L1`.

## Test/Build Signals

Signals include successful JSON parsing, alias generation for all three event names, and metric resolution for formulas that reference `PM_ST_MISS_L1`. A runtime smoke test can collect `PM_ST_CMPL` and `PM_ST_MISS_L1` on a store-heavy workload to confirm perf recognizes the events.
