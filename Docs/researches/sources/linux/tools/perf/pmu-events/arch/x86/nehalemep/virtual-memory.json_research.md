# Research: sources/linux/tools/perf/pmu-events/arch/x86/nehalemep/virtual-memory.json

## Purpose

`virtual-memory.json` defines 14 Nehalem EP virtual-memory events for perf. It covers DTLB load misses, generic DTLB misses, second-level TLB hits, page-walk completion, ITLB flushes and misses, large ITLB hits, and retired memory operations that miss the TLB.

The file supplies the Nehalem EP PMU aliases needed to diagnose address-translation pressure and instruction/data TLB behavior.

## Important APIs and Data Structures

The file is a JSON array of event dictionaries with `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, and `SampleAfterValue`. Three entries include `PEBS`.

Important families are `DTLB_LOAD_MISSES`, `DTLB_MISSES`, `ITLB_MISSES`, `ITLB_FLUSH`, `LARGE_ITLB`, `ITLB_MISS_RETIRED`, `MEM_LOAD_RETIRED.DTLB_MISS`, and `MEM_STORE_RETIRED.DTLB_MISS`.

All entries list programmable counters `0,1,2,3`, so they are generic core PMU events rather than fixed-counter metadata.

## Control Flow

The file has no executable logic. Perf converts each JSON object into a named event alias. Runtime collection programs the event selector and unit mask for the selected DTLB, ITLB, page-walk, or retired-memory condition.

PEBS-marked retired events can be used for precise attribution of instructions, loads, or stores associated with TLB misses.

## Dependencies

The table depends on Nehalem EP TLB event encodings and perf's support for PEBS metadata. It also depends on the core counter inventory because all entries consume generic programmable counters.

The file complements cache and memory events: cache misses show data movement, while these entries show whether address translation is part of the bottleneck.

## Integration Points

These aliases integrate with `perf stat` for aggregate TLB miss rates and with sampling workflows for precise TLB-miss attribution. `DTLB_LOAD_MISSES.*` and `DTLB_MISSES.*` distinguish load-oriented misses from broader DTLB miss handling, while `ITLB_MISSES.*` covers instruction fetch translation.

The retired DTLB and ITLB events are useful integration points for source-level investigations because they can be correlated with code locations when precise sampling is available.

## Risks

The table contains similarly named first-level, second-level, and page-walk events. Confusing `STLB_HIT`, `ANY`, and `WALK_COMPLETED` can lead to incorrect conclusions about whether misses are satisfied by the second-level TLB or require a walk.

PEBS support is limited to specific retired events; assuming all TLB events are precise would be incorrect. Counter pressure is also possible because every event uses generic programmable counters.

## Test and Build Signals

Useful checks include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/nehalemep/virtual-memory.json` reports 14 entries.
- Every object has `EventName`, `EventCode`, `UMask`, `Counter`, and `SampleAfterValue`.
- Expected aliases include `DTLB_LOAD_MISSES.ANY`, `DTLB_MISSES.WALK_COMPLETED`, `ITLB_MISSES.ANY`, `ITLB_MISS_RETIRED`, `MEM_LOAD_RETIRED.DTLB_MISS`, and `MEM_STORE_RETIRED.DTLB_MISS`.
- Three entries carry `PEBS`: `ITLB_MISS_RETIRED`, `MEM_LOAD_RETIRED.DTLB_MISS`, and `MEM_STORE_RETIRED.DTLB_MISS`.
- Perf generation should expose the aliases and preserve PEBS metadata for precise retired TLB miss events.
