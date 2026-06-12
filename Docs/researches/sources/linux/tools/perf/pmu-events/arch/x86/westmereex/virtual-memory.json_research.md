# Research: sources/linux/tools/perf/pmu-events/arch/x86/westmereex/virtual-memory.json

## Purpose

This file defines 22 Westmere-EX PMU aliases for address translation and TLB behavior. It covers DTLB load misses, general DTLB misses, page-walk completion and cycles, second-level TLB hits, EPT walk cycles, ITLB flushes, ITLB miss variants, large ITLB hits, and precise retired load/store TLB misses.

## Important APIs/Data Structures

The file is a JSON array of pmu-events records. Important fields include:

- `EventName`: aliases such as `DTLB_LOAD_MISSES.ANY`, `DTLB_MISSES.WALK_CYCLES`, `EPT.WALK_CYCLES`, `ITLB_FLUSH`, `ITLB_MISSES.ANY`, `LARGE_ITLB.HIT`, `MEM_LOAD_RETIRED.DTLB_MISS`, and `MEM_STORE_RETIRED.DTLB_MISS`.
- `EventCode` and `UMask`: raw selector pair for TLB-related hardware events.
- `Counter`: allowed generic counters, generally `0,1,2,3`.
- `PEBS`: set on precise retired ITLB/load/store miss records.
- `SampleAfterValue` and `BriefDescription`: default sampling period and user-visible explanation.

## Control Flow

There is no executable control flow. The data is organized by translation domain: DTLB load miss subevents, broader DTLB miss subevents, EPT, ITLB, and retired memory-operation TLB miss events. Perf generation code consumes the array and exposes aliases for runtime event selection.

## Dependencies

The file depends on Westmere-EX PMU definitions for TLB and page-walk events, including virtualization-related EPT walk cycles. PEBS support is required for precise retired TLB miss sampling. The generator must preserve the schema fields and associate these records with the Westmere-EX model.

## Integration Points

These aliases integrate with perf's PMU event namespace and are commonly correlated with `memory.json` and `cache.json` when diagnosing memory latency. They also connect to `pipeline.json` stall and retirement counters when attributing pipeline impact to translation misses.

## Risks

Several aliases differ only by `UMask`, so mask errors can swap walk-cycle, walk-completed, second-level-hit, and page-directory-miss meanings. Descriptions around PDE misses and large pages are architecture-specific; misleading text can cause bad interpretation. PEBS markings on retired miss aliases should not be changed without verifying hardware support.

## Test/Build Signals

Useful checks include JSON parse success, pmu-events generation, unique event names, and preservation of `PEBS` on precise retired miss records. Representative generated-event lookup should cover `DTLB_LOAD_MISSES.WALK_CYCLES`, `ITLB_MISSES.ANY`, and `MEM_LOAD_RETIRED.DTLB_MISS`.
