# Research: sources/linux/tools/perf/pmu-events/arch/x86/nehalemex/virtual-memory.json

## Purpose

`virtual-memory.json` defines 14 Nehalem EX virtual-memory events for perf. It covers data TLB load misses, generic DTLB misses, second-level TLB hits, completed page walks, ITLB flushes and misses, large ITLB hits, and retired load/store/instruction events that miss the TLB.

The file provides the Nehalem EX event aliases needed to analyze address-translation overhead.

## Important APIs and Data Structures

The file is a JSON array of event dictionaries with `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, and `SampleAfterValue`. Three entries include `PEBS`.

Important families include `DTLB_LOAD_MISSES`, `DTLB_MISSES`, `ITLB_FLUSH`, `ITLB_MISSES`, `ITLB_MISS_RETIRED`, `LARGE_ITLB`, `MEM_LOAD_RETIRED.DTLB_MISS`, and `MEM_STORE_RETIRED.DTLB_MISS`.

All entries use generic programmable counters `0,1,2,3`; no fixed counters or MSR filters are present.

## Control Flow

The JSON has no executable control flow. Perf generation converts each entry into an alias. Runtime collection programs the event code and unit mask for the selected TLB or page-walk condition.

The PEBS-marked retired events can provide precise sampling for code locations associated with instruction TLB, load DTLB, or store DTLB misses.

## Dependencies

The file depends on Nehalem EX TLB event encodings and perf's PEBS handling. It also depends on generic core counters described by the architecture's PMU metadata.

It complements cache and memory event files: TLB events explain translation overhead, while cache and offcore events explain data movement and memory service location.

## Integration Points

These aliases integrate with `perf stat` for TLB miss rates and with sampling workflows for precise attribution of retired TLB-miss events.

The `DTLB_LOAD_MISSES.*`, `DTLB_MISSES.*`, and `ITLB_MISSES.*` families let users distinguish second-level TLB hits from completed page walks and separate instruction-side translation issues from data-side issues.

## Risks

The naming is close enough that first-level misses, second-level hits, and page walks can be confused. `STLB_HIT` should not be interpreted as a completed page walk, and `WALK_COMPLETED` should not be treated as all TLB misses.

PEBS precision is limited to the marked retired events. Aggregate miss and walk events are useful counters but do not by themselves provide precise sampled attribution.

All entries use generic counters, so collecting many of them with other programmable events can create scheduling pressure.

## Test and Build Signals

Useful checks include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/nehalemex/virtual-memory.json` reports 14 entries.
- Every object has `EventName`, `EventCode`, `UMask`, `Counter`, and `SampleAfterValue`.
- Expected aliases include `DTLB_LOAD_MISSES.ANY`, `DTLB_MISSES.STLB_HIT`, `ITLB_MISSES.WALK_COMPLETED`, `ITLB_MISS_RETIRED`, `MEM_LOAD_RETIRED.DTLB_MISS`, and `MEM_STORE_RETIRED.DTLB_MISS`.
- `ITLB_MISS_RETIRED`, `MEM_LOAD_RETIRED.DTLB_MISS`, and `MEM_STORE_RETIRED.DTLB_MISS` carry `PEBS`.
- Perf generation should expose all aliases and preserve PEBS metadata on the three retired miss events.
