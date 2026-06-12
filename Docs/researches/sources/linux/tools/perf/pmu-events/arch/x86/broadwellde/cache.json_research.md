# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwellde/cache.json

## Purpose

`cache.json` defines Broadwell-DE core PMU events for cache hierarchy behavior and offcore request tracking. It gives perf the event selectors needed to count L1D replacements and outstanding misses, L2 demand requests and line fills, LLC hit/miss load classifications, retired memory uops, offcore requests, and split/lock-related cache behavior.

## Important APIs and Data Structures

- The file is a JSON array of 76 event objects.
- Common event fields are `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, and `SampleAfterValue`.
- Scheduling and semantic modifiers include `CounterMask`, `AnyThread`, `PEBS`, `Data_LA`, `Errata`, and offcore-specific MSR programming fields where applicable.
- Event families include `L1D`, `L1D_PEND_MISS`, `L2_DEMAND_RQSTS`, `L2_LINES_IN`, `L2_LINES_OUT`, `L2_RQSTS`, `L2_TRANS`, `LONGEST_LAT_CACHE`, `MEM_LOAD_UOPS_*_RETIRED`, `MEM_UOPS_RETIRED`, `OFFCORE_REQUESTS`, `OFFCORE_REQUESTS_BUFFER`, `OFFCORE_REQUESTS_OUTSTANDING`, `OFFCORE_RESPONSE`, `LOCK_CYCLES`, and `SQ_MISC`.
- Several load events are PEBS-capable and mark `Data_LA`, which allows sampled data address attribution.

## Control Flow

This is a declarative perf event catalog. During build, perf validates and compiles these records into PMU event tables. At runtime, perf resolves names such as `L1D.REPLACEMENT` or `MEM_LOAD_UOPS_RETIRED.L3_MISS` to event select, umask, counter, and modifier settings, then programs hardware counters accordingly. Metrics in `bdwde-metrics.json` consume many of these event names as operands.

The event families form a conceptual flow through the memory hierarchy: L1 miss and fill-buffer pressure feed L2 transactions, L2 line state transitions feed LLC and offcore activity, and retired load/uop events provide attribution at instruction retirement. Offcore entries require special care because their filters are encoded through auxiliary MSR state rather than only `EventCode` and `UMask`.

## Dependencies

The file depends on perf's x86 JSON schema, Intel Broadwell-DE PMU encodings, PEBS support, offcore response programming support, and the availability of generic core counters listed in `counter.json`. Metric formulas depend on these exact `EventName` strings for memory-bound, cache-miss, data-sharing, bandwidth, and latency metrics.

## Integration Points

Cache events appear in `perf list` and can be measured directly with `perf stat -e` or sampled with `perf record` when the event supports sampling. They are also integrated into Broadwell-DE TMA metrics, especially `tma_l1_bound`, `tma_l2_bound`, `tma_l3_bound`, `tma_dram_bound`, memory bandwidth, memory latency, split-load/store, lock, and data-sharing diagnostics.

## Risks

The main risks are wrong umasks, incorrect counter restrictions, and stale errata annotations. PEBS/Data_LA events can silently lose expected attribution if kernel or hardware support is missing. Offcore events are especially fragile because incorrect filter/MSR programming changes what traffic is counted. Events with `AnyThread` or `CounterMask` have different semantics from simple incrementing events and must not be treated as equivalent raw counts in formulas.

## Test and Build Signals

Build signals include valid JSON and successful perf PMU event generation. Runtime signals include `perf list` showing cache and offcore events, direct `perf stat` measurements for representative events such as `L1D.REPLACEMENT`, `L2_RQSTS.ALL_DEMAND_DATA_RD`, `MEM_LOAD_UOPS_RETIRED.L3_MISS`, and `OFFCORE_REQUESTS_OUTSTANDING.DEMAND_DATA_RD`, and successful metric resolution for memory-bound TMA metrics. PEBS-capable events should be spot-checked with sampling on Broadwell-DE hardware when available.
