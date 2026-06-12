# Research: sources/linux/tools/perf/pmu-events/arch/x86/sandybridge/cache.json

## Purpose

This file defines Sandy Bridge cache and offcore memory hierarchy performance events for perf's PMU event metadata set. It is a JSON array of 173 core-event records covering L1D allocation/replacement, L1D pending misses, L2 requests/transitions/line movement, last-level-cache references and misses, memory uop retirement by cache level, offcore request buffering/outstanding counts, and a large set of `OFFCORE_RESPONSE` request/response combinations.

## Important APIs and Data Structures

The primary data structure is a perf event record with `EventName`, `EventCode`, `UMask`, `BriefDescription`, `SampleAfterValue`, and usually `Counter`. Several records add qualifier fields: `CounterMask` for cycle/occupancy threshold events, `AnyThread` for core-wide accounting, `PEBS` for precise sampling support, and `PublicDescription` for longer user-facing explanations.

The notable special-case schema is the offcore response family. Those entries use `EventCode` values such as `0xB7`/`0xBB` and add `MSRIndex` plus `MSRValue` so the event selector can program an offcore response filter. That makes the event name itself only part of the contract; the MSR filter value is required to distinguish request classes and snoop/local/remote response conditions.

Major event families include `L1D`, `L1D_PEND_MISS`, `L2_RQSTS`, `L2_TRANS`, `MEM_LOAD_UOPS_RETIRED`, `MEM_UOPS_RETIRED`, `OFFCORE_REQUESTS`, `OFFCORE_REQUESTS_OUTSTANDING`, and `OFFCORE_RESPONSE`.

## Control Flow

There is no executable control flow in the file. The effective flow is declarative: the PMU event tooling reads each JSON object, validates common event fields, converts the Sandy Bridge event selector fields into perf aliases, and exposes them to users and metric expressions. For offcore events, the consuming path must additionally apply the `MSRIndex`/`MSRValue` filter before the raw event has the semantics described by `EventName`.

## Dependencies

The file depends on the Sandy Bridge core PMU event schema and on the presence of programmable core counters described separately in `counter.json`. Events with `Counter: "2"` or fixed counter masks have scheduling constraints that consumers must respect. Metric definitions in `snb-metrics.json` depend on several names from this file, including memory hierarchy events such as `MEM_LOAD_UOPS_RETIRED.LLC_HIT`, `MEM_LOAD_UOPS_MISC_RETIRED.LLC_MISS`, `CYCLE_ACTIVITY`-adjacent stall inputs from other files, and cache-hit/miss ratios.

## Integration Points

These event names are user-facing perf aliases and metric inputs. Cache events integrate with Sandy Bridge metric groups such as `CacheHits`, `CacheMisses`, `MemoryBound`, `MemoryBW`, `MemoryLat`, `MemOffcore`, and `Offcore`. The file also complements `memory.json`, which defines more load-latency and offcore DRAM filters, and `virtual-memory.json`, which covers TLB/page-walk causes.

## Risks

The largest risk is silent semantic drift in offcore filters: an incorrect `MSRValue` can produce a valid raw event with the wrong request/response meaning. Counter constraints are another risk because many events list all four generic counters, while some pending/offcore events restrict to a specific counter or use `CounterMask`; bad scheduling can make an event unavailable or change cycle-count semantics. Duplicate-looking names across cache and memory files also require exact alias matching, not prefix-based grouping.

## Test and Build Signals

The file is valid JSON and should parse as an array of event objects. Useful validation signals are: every object has an `EventName`, `EventCode`, and `UMask`; offcore response entries that require filtering include `MSRIndex` and `MSRValue`; event names referenced by `snb-metrics.json` remain stable; and counter fields only name counters supported by `counter.json` for the Sandy Bridge core PMU.
