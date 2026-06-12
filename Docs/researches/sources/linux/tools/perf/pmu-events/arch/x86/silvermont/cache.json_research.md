# Research: sources/linux/tools/perf/pmu-events/arch/x86/silvermont/cache.json

## Purpose

This JSON file defines Silvermont cache, memory-retirement, L2 queue, offcore-response, and replay/hazard buffer aliases for perf. It contains 77 core PMU events covering L2 queue rejection, instruction-cache fetch stalls, L2 cache references and misses, retired memory uops, offcore response classes, and `REHABQ` load/store hazards.

## Important APIs/Data Structures

The file is a JSON array of event objects. Common fields are `BriefDescription`, `Counter`, `EventCode`, `EventName`, `SampleAfterValue`, and usually `UMask`. Many `OFFCORE_RESPONSE` entries also include `MSRIndex` and `MSRValue`, and some memory-retirement aliases include `PEBS`.

The dominant family is `OFFCORE_RESPONSE`, with 57 aliases using event code `0xB7` plus MSR filters. Other families include `REHABQ`, `MEM_UOPS_RETIRED`, `LONGEST_LAT_CACHE`, `CORE_REJECT_L2Q`, `L2_REJECT_XQ`, and `FETCH_STALL.ICACHE_FILL_PENDING_CYCLES`.

## Control Flow

There is no executable control flow. Perf's pmu-events tooling parses the JSON and exposes each `EventName` as a Silvermont core PMU alias. Runtime collection programs the listed event code and unit mask, and for offcore events also writes the filter value named by `MSRIndex` and `MSRValue`.

Event-name suffixes encode request type, cache outcome, snoop outcome, and outstanding-state semantics. For example, offcore aliases distinguish demand data reads, code reads, RFOs, prefetches, writebacks, L2 misses, HITM from another core, no-forward hits, and snoop misses.

## Dependencies

The file depends on Silvermont core PMU event encoding and offcore-response MSR filter support. It also depends on the architecture directory mapping to imply the core PMU, because these entries do not carry a `Unit` field. Counter constraints list `Counter: "0,1"`, matching Silvermont's two generic programmable counters.

## Integration Points

These aliases integrate with `perf list`, `perf stat -e`, and sampling workflows on Silvermont systems. `MEM_UOPS_RETIRED` events connect cache outcomes to retired loads and stores, `OFFCORE_RESPONSE` events expose where L2 misses are served, and queue or hazard events help diagnose backpressure that is not visible from simple cache miss counts.

## Risks

The main risk is filter correctness. Offcore-response aliases can parse correctly while counting the wrong condition if `MSRValue` is corrupted or ignored. The two-counter constraint limits which combinations can be scheduled together. `PEBS` support is present only on selected memory-retirement aliases, so sampling capability is not uniform across the file.

## Test/Build Signals

The file parses as valid JSON and contains 77 entries. Build validation should check that all 57 `OFFCORE_RESPONSE` aliases retain their `MSRIndex` and `MSRValue` fields. Runtime smoke tests on Silvermont should verify `perf list` visibility and successful counting for representative aliases such as `LONGEST_LAT_CACHE.MISS`, `MEM_UOPS_RETIRED.L2_MISS_LOADS`, `OFFCORE_RESPONSE.DEMAND_DATA_RD.L2_MISS.ANY`, and `REHABQ.LD_SPLITS`.
