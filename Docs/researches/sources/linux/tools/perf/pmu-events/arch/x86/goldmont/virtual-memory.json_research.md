# Research: sources/linux/tools/perf/pmu-events/arch/x86/goldmont/virtual-memory.json

## Purpose
This JSON array defines seven Goldmont virtual-memory PMU events. It focuses on instruction TLB misses, retired memory uops with DTLB misses, and page-walk cycle accounting split across total, data-side, and instruction-side walks.

## Important APIs/Data Structures
Records use `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, and `SampleAfterValue`. Three records include `PEBS` and `Data_LA`, which signal precise sampling and data linear-address availability for DTLB miss load/store events. Event prefixes are `ITLB`, `MEM_UOPS_RETIRED`, and `PAGE_WALKS`.

## Control Flow
The file has no executable flow. Consumers resolve a named virtual-memory event to its code and mask, then configure one of generic counters `0,1,2,3`. For the retired DTLB miss events, the `PEBS` and `Data_LA` fields affect how sampled records can be interpreted.

## Dependencies
The descriptors depend on Goldmont PMU encodings for event codes `0x05`, `0x81`, and `0xD0`. They also depend on the consumer understanding the distinction between page-walk cycles and retired uop miss counts.

## Integration Points
This file is the Goldmont virtual-memory category and complements pipeline and cache events. Its DTLB and ITLB counters are natural inputs for analyses that correlate stalled execution, fetch pressure, and page-table walk cost.

## Risks
`MEM_UOPS_RETIRED.DTLB_MISS` aggregates load and store forms, while the other two split them; using both together can double count if interpreted as independent totals. Page-walk cycle events are latency-style counters, not miss occurrence counters. `Data_LA` is available only on the PEBS DTLB records, so address attribution should not be assumed for all events.

## Test/Build Signals
The file parsed as a JSON array with 7 records. All events use generic counters `0,1,2,3` and sample period `200003`; three records carry both `PEBS` and `Data_LA`.
