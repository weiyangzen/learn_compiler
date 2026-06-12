# Research: sources/linux/tools/perf/pmu-events/arch/x86/westmereep-dp/virtual-memory.json

## Purpose

This file defines 22 Westmere-EP DP virtual-memory PMU events. It covers DTLB and ITLB misses, page-walk completion and cycles, EPT walk cycles, ITLB flushes, large ITLB hits, and retired load/store DTLB misses.

## Important APIs/Data Structures

The file is a JSON array with `BriefDescription`, `Counter`, `EventCode`, `EventName`, `SampleAfterValue`, and `UMask`, plus `PEBS` on retired memory DTLB miss events. Event families include `DTLB_LOAD_MISSES`, `DTLB_MISSES`, `ITLB_MISSES`, `EPT`, `LARGE_ITLB`, `MEM_LOAD_RETIRED`, and `MEM_STORE_RETIRED`.

## Control Flow

There is no executable control flow. Consumers enumerate the array and map each TLB event name to event code/umask fields. The DP table includes large-page walk completion entries for both DTLB load misses and ITLB misses, plus a `DTLB_MISSES.PDE_MISS` entry.

## Dependencies

The entries depend on Westmere-EP DP virtual-memory PMU encodings. Most events are available on generic counters `0,1,2,3`; `MEM_LOAD_RETIRED.DTLB_MISS` and `MEM_STORE_RETIRED.DTLB_MISS` are PEBS-capable precise events.

## Integration Points

Perf can use these names for TLB-miss, page-walk, EPT, and large-page analysis on the DP model. The file complements memory/cache event groups by focusing on address translation rather than cache-fill responses.

## Risks

The DP virtual-memory file is not identical to the SP file: it contains three entries absent from SP. Treating DP and SP as interchangeable would expose unsupported names or incorrect event masks on one model.

## Test/Build Signals

Checks should confirm 22 entries, PEBS markers on the two retired DTLB miss events, and presence of `DTLB_LOAD_MISSES.LARGE_WALK_COMPLETED`, `DTLB_MISSES.PDE_MISS`, and `ITLB_MISSES.LARGE_WALK_COMPLETED`. JSON parsing and perf event generation should preserve the dotted family names.
