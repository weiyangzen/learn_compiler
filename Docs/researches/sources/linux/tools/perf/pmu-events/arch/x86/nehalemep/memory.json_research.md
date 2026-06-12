# Research: sources/linux/tools/perf/pmu-events/arch/x86/nehalemep/memory.json

## Purpose

This file defines Nehalem EP memory-focused offcore response events for perf. It narrows offcore-response aliases to DRAM and LLC-miss outcomes for different request classes, including any data, ifetch, RFO, core writeback, demand data, demand ifetch, demand RFO, prefetch, and prefetch subtypes.

The file contains 67 event records, all in the `OFFCORE_RESPONSE` family.

## Important APIs/Data Structures

Each JSON object maps a named offcore memory alias to a hardware event plus MSR filter:

- `EventName`: aliases such as `OFFCORE_RESPONSE.DEMAND_DATA.LOCAL_DRAM`, `OFFCORE_RESPONSE.PF_DATA.ANY_LLC_MISS`, and `OFFCORE_RESPONSE.ANY_REQUEST.REMOTE_DRAM`.
- `EventCode` and `UMask`: base PMU event selector for offcore response.
- `MSRIndex` and `MSRValue`: auxiliary offcore-response filter programming that selects request and response classes.
- `Counter`: eligible generic counters.
- `SampleAfterValue`: default sampling period.
- `BriefDescription`: text explaining the selected request/response combination.

The data shape is a matrix of request classes crossed with response classes such as any DRAM, any LLC miss, local DRAM, and remote DRAM.

## Control Flow

There is no direct control flow. Perf's table generator reads the records and preserves both the PMU selector and offcore MSR filter. At runtime, requesting one alias programs the core PMU event and the matching MSR filter so the counter increments only for the specified offcore response combination.

## Dependencies

The file depends on the Nehalem EP core PMU, perf support for offcore response MSR filters, the counter metadata for generic counter availability, and the architecture/model mapping that selects Nehalem EP event tables.

## Integration Points

The file integrates with `perf list` and `perf stat` for memory locality analysis. It is especially relevant to NUMA and cache-miss studies because it separates local versus remote DRAM and LLC-miss classes. It complements `cache.json`, which contains a wider set of offcore response locations and cache hierarchy events.

## Risks

The main risk is losing or corrupting `MSRValue`, because many aliases share base event selectors and differ only by offcore filter bits. Local/remote DRAM interpretation depends on the platform topology and home-agent behavior, so counts need hardware context. Because all records are in one family, duplicate-looking descriptions can hide distinct request classes.

## Test/Build Signals

Validation should parse JSON and verify generated entries include `MSRIndex` and `MSRValue`. Runtime smoke tests should select representative aliases for local DRAM, remote DRAM, and any LLC miss. On suitable hardware, locality tests can compare local and remote DRAM counts under controlled NUMA placement.
