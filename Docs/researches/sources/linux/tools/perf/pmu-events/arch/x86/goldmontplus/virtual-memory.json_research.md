# Research: sources/linux/tools/perf/pmu-events/arch/x86/goldmontplus/virtual-memory.json

## Purpose
This JSON array defines 18 Goldmont Plus virtual-memory PMU events. It expands beyond Goldmont by splitting DTLB and ITLB walk completions by page size, adding walk-pending events, EPT walk-pending tracking, and STLB flush tracking.

## Important APIs/Data Structures
Records use `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, and `SampleAfterValue`. Three retired DTLB records carry `PEBS` and `Data_LA`. Event families include `DTLB_LOAD_MISSES`, `DTLB_STORE_MISSES`, `ITLB_MISSES`, `EPT`, `MEM_UOPS_RETIRED`, and `TLB_FLUSHES`.

## Control Flow
Consumers program generic counters `0,1,2,3` for the selected event. Walk-completed events classify page sizes, walk-pending events count in-flight page-walk pressure, and retired DTLB miss events provide precise load/store attribution where `PEBS` and `Data_LA` are present.

## Dependencies
The file depends on Goldmont Plus PMU encodings `0x08`, `0x49`, `0x4F`, `0x81`, `0x85`, `0xBD`, and `0xD0`. It has no MSR filters or metric formulas.

## Integration Points
This category feeds memory hierarchy and front-end analysis. DTLB events connect to load/store behavior; ITLB and EPT walk events connect to fetch stalls and virtualization-sensitive workloads; TLB flushes provide context for sudden translation-cache churn.

## Risks
Walk-completed page-size events and walk-pending events measure different concepts and should not be added blindly. `MEM_UOPS_RETIRED.DTLB_MISS` is broader than the load/store-specific records. Address attribution is available only for the three PEBS/Data_LA retired DTLB events.

## Test/Build Signals
The file parsed as a JSON array with 18 records. All records target generic counters `0,1,2,3`; sample periods are `20003`, `200003`, and `2000003`.
