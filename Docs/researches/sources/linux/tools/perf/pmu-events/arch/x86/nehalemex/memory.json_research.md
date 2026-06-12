# Research: sources/linux/tools/perf/pmu-events/arch/x86/nehalemex/memory.json

## Purpose

`memory.json` defines 67 Nehalem EX memory-oriented offcore response events for perf. It focuses on offcore request classes and where those requests are satisfied: any DRAM, local DRAM, remote DRAM, or any LLC miss.

The file supports memory locality and LLC-miss analysis for data reads, instruction fetches, RFOs, writebacks, streaming stores, and prefetch classes.

## Important APIs and Data Structures

The file is a JSON array of event dictionaries with `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, `SampleAfterValue`, `MSRIndex`, and `MSRValue`.

All entries are `OFFCORE_RESPONSE.*` aliases using event code `0xB7`, unit mask `0x1`, counter `2`, and MSR index `0x1A6`. The event-specific meaning is encoded primarily in `MSRValue`.

Important request classes include `ANY_DATA`, `ANY_IFETCH`, `ANY_REQUEST`, `ANY_RFO`, `COREWB`, `DATA_IFETCH`, `PF_DATA`, `PF_IFETCH`, `PF_RFO`, and `PREFETCH`, each with locality or miss-result variants.

## Control Flow

The JSON has no executable control flow. Perf generation emits aliases for each offcore response filter. At runtime, selecting one of these events requires programming the event selector plus the MSR filter value from `MSRValue`.

Because all entries use counter `2`, grouping multiple entries from this file can require multiplexing or fail scheduling depending on the requested event set.

## Dependencies

The file depends on Nehalem EX offcore response MSR semantics, especially `MSRIndex` `0x1A6`. It also depends on perf preserving counter constraints and MSR filter values during alias generation.

It complements `cache.json`, which contains a larger offcore response set plus cache hierarchy events. This file provides a memory-focused subset centered on DRAM locality and LLC miss outcomes.

## Integration Points

The aliases integrate with `perf stat` and sampling/counting workflows that investigate local versus remote memory service, LLC misses, and prefetch behavior.

The request-class naming makes it possible to compare demand data reads, instruction fetches, RFOs, writebacks, and hardware prefetches with consistent locality suffixes such as `LOCAL_DRAM`, `REMOTE_DRAM`, `ANY_DRAM`, and `ANY_LLC_MISS`.

## Risks

The critical risk is losing or corrupting `MSRValue`. Since every event shares the same base event code, unit mask, counter, and MSR index, the MSR value is what distinguishes request and response filters.

The counter `2` constraint is also important. Ignoring it can make generated event groups invalid on hardware.

The offcore names are similar and hierarchical. Confusing request classes, especially `ANY_DATA`, `DATA_IFETCH`, and `ANY_REQUEST`, can change the scope of a memory-locality analysis.

## Test and Build Signals

Useful checks include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/nehalemex/memory.json` reports 67 entries.
- Every entry is an `OFFCORE_RESPONSE.*` event with `EventCode` `0xB7`, `UMask` `0x1`, `Counter` `2`, and `MSRIndex` `0x1A6`.
- Every entry should preserve an event-specific `MSRValue`.
- Expected suffixes include `ANY_DRAM`, `ANY_LLC_MISS`, `LOCAL_DRAM`, and `REMOTE_DRAM`.
- Perf generation should keep MSR filters and counter constraints visible to runtime scheduling.
