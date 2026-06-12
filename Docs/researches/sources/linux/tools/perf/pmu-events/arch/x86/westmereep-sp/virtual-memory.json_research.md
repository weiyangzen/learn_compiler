# Research: sources/linux/tools/perf/pmu-events/arch/x86/westmereep-sp/virtual-memory.json

## Purpose

This file defines 19 Westmere-EP SP virtual-memory PMU events. It covers DTLB and ITLB misses, page-walk completion and cycles, EPT walk cycles, ITLB flushes, large ITLB hits, and retired load/store DTLB misses.

## Important APIs/Data Structures

The file is a JSON array with `BriefDescription`, `Counter`, `EventCode`, `EventName`, `SampleAfterValue`, and `UMask`; `PEBS` appears on `MEM_LOAD_RETIRED.DTLB_MISS` and `MEM_STORE_RETIRED.DTLB_MISS`. Event families include `DTLB_LOAD_MISSES`, `DTLB_MISSES`, `ITLB_MISSES`, `EPT`, `LARGE_ITLB`, `MEM_LOAD_RETIRED`, and `MEM_STORE_RETIRED`.

## Control Flow

There is no executable control flow. Consumers enumerate the entries and expose the symbolic TLB event names as raw PMU encodings. Compared with the DP virtual-memory file, this SP file omits `DTLB_LOAD_MISSES.LARGE_WALK_COMPLETED`, `DTLB_MISSES.PDE_MISS`, and `ITLB_MISSES.LARGE_WALK_COMPLETED`.

## Dependencies

The entries depend on Westmere-EP SP address-translation PMU encodings and generic counters `0,1,2,3`. The retired DTLB miss events depend on PEBS support for precise load/store sampling.

## Integration Points

Perf can use these names for SP TLB, page-walk, EPT, and retired DTLB-miss analysis. The file complements cache and memory event tables by isolating translation behavior from cache-response behavior.

## Risks

The SP table has fewer entries than the DP table. Treating them as identical would add unsupported or model-inaccurate large-walk/PDE events to SP. The PEBS markers on retired load/store DTLB misses must also be preserved for precise sampling semantics.

## Test/Build Signals

Validation should confirm 19 entries, absence of the three DP-only virtual-memory names, and PEBS on the two retired DTLB miss events. Perf event generation should preserve `DTLB_LOAD_MISSES.*`, `DTLB_MISSES.*`, and `ITLB_MISSES.*` family names.
