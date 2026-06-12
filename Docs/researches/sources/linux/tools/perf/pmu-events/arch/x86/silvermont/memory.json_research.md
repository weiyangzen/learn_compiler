# Research: sources/linux/tools/perf/pmu-events/arch/x86/silvermont/memory.json

## Purpose

This JSON file defines the Silvermont memory-ordering machine-clear alias for perf. It contains one core PMU event, `MACHINE_CLEARS.MEMORY_ORDERING`, which counts pipeline clears caused by memory ordering issues.

## Important APIs/Data Structures

The file is a JSON array with one event object. The object includes `BriefDescription`, `Counter`, `EventCode`, `EventName`, `PublicDescription`, `SampleAfterValue`, and `UMask`.

The alias uses event code `0xC3`, unit mask `0x2`, counters `0,1`, and sample-after value `200003`. It does not include a `Unit` field, matching the Silvermont core event-table style.

## Control Flow

There is no executable control flow. Perf parses this object and exposes `MACHINE_CLEARS.MEMORY_ORDERING` as a Silvermont core PMU alias. Runtime use programs event code `0xC3` with mask `0x2` on a generic core counter.

## Dependencies

The event depends on Silvermont implementing the `MACHINE_CLEARS` memory-ordering subevent. It also depends on the common pmu-events parser and the Silvermont counter topology, where only generic counters `0,1` are listed for this alias.

## Integration Points

This alias integrates with memory and pipeline investigations. It complements cache and virtual-memory events by distinguishing ordering-related pipeline clears from cache misses, TLB misses, and floating-point assists. It also pairs with broader `MACHINE_CLEARS` aliases in `pipeline.json`.

## Risks

The event counts pipeline clears, not all memory ordering stalls or all memory operations. Treating it as a bandwidth or latency counter would be incorrect. Because the file has only one alias, any schema or encoding error removes all Silvermont events in this category.

## Test/Build Signals

The file parses as valid JSON and contains one entry. Build validation should confirm `MACHINE_CLEARS.MEMORY_ORDERING` keeps event code `0xC3` and unit mask `0x2`. Runtime smoke testing should verify the alias appears in `perf list` and can be counted on supported Silvermont systems.
