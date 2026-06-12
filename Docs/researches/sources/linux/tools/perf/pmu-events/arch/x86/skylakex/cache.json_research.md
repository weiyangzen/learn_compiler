# Research: sources/linux/tools/perf/pmu-events/arch/x86/skylakex/cache.json

## Purpose

This JSON file defines Skylake-X core PMU cache, memory-access, snoop, and offcore-response events for Linux `perf`. It covers L1D and L2 behavior, load-retirement source levels, L3 hit/miss outcomes, memory instruction categories, offcore request queues, software prefetches, split/locked accesses, and detailed offcore response filters.

The file contains 157 event records. It is one of the central raw event tables used by Skylake-X cache and memory metrics.

## Important APIs/Data Structures

The top-level structure is a JSON array of event objects. Important fields include `EventName`, `EventCode`, `UMask`, `Counter`, `CounterMask`, `SampleAfterValue`, `BriefDescription`, `PublicDescription`, `MSRIndex`, `MSRValue`, `PEBS`, `Data_LA`, `AnyThread`, `Deprecated`, and `Errata`.

Major families include `L1D.*`, `L1D_PEND_MISS.*`, `L2_RQSTS.*`, `L2_LINES_IN.*`, `L2_LINES_OUT.*`, `LONGEST_LAT_CACHE.*`, `MEM_INST_RETIRED.*`, `MEM_LOAD_RETIRED.*`, `MEM_LOAD_L3_HIT_RETIRED.*`, `MEM_LOAD_L3_MISS_RETIRED.*`, `OFFCORE_REQUESTS.*`, `OFFCORE_REQUESTS_OUTSTANDING.*`, `OFFCORE_RESPONSE.*`, `CORE_SNOOP_RESPONSE.*`, `IDI_MISC.*`, `SQ_MISC.*`, and `SW_PREFETCH_ACCESS.*`.

The `OFFCORE_RESPONSE.*` records are structurally important because they share event codes `0xB7, 0xBB` and rely on `MSRIndex`/`MSRValue` filters to select request and response classes. Several memory-instruction records are marked `PEBS: 1` and `Data_LA: 1`, enabling precise sampling and data linear-address attribution. `LONGEST_LAT_CACHE.*` carries erratum marker `SKL057`, and `L2_LINES_OUT.USELESS_PREF` is marked deprecated.

## Control Flow

There is no procedural control flow. Perf's pmu-events generator parses the JSON and creates generated event tables. Runtime lookup turns a symbolic event into core PMU programming data, with extra configuration for offcore-response MSRs when present.

The effective control path for offcore events has one additional stage: perf must program both the event select code and the associated offcore response MSR filter. For PEBS-capable memory instruction events, perf must also route sampling through the precise-event path if the user requests precise sampling.

## Dependencies

The file depends on the Skylake-X x86 core PMU backend for ordinary event codes, counter masks, precise events, data address capture, any-thread counting, and offcore response MSR programming. It also depends on `counter.json`, which states that the core unit has four generic counters and three fixed counters.

Higher-level Skylake-X metrics depend on these names for cache hierarchy rates, memory-bound analysis, L3 local/remote behavior, snoop outcomes, and offcore request pressure. The offcore records depend on model-specific filter values being correct for Skylake-X.

## Integration Points

These records integrate with `perf list`, `perf stat -e`, and `perf record -e`. `MEM_INST_RETIRED.*` and related PEBS records integrate with precise load/store sampling and data-address profiling. `OFFCORE_RESPONSE.*` integrates with model-specific offcore MSR configuration, allowing command lines and metrics to distinguish demand data reads, RFOs, code reads, prefetch classes, L3 hits, remote DRAM, and snoop outcomes.

The file also integrates with metric expressions that use canonical names such as `LONGEST_LAT_CACHE.MISS`, `MEM_LOAD_RETIRED.L3_MISS`, `L2_RQSTS.MISS`, and `OFFCORE_REQUESTS_OUTSTANDING.*`.

## Risks

The highest risk is silent semantic drift in offcore filters. Many `OFFCORE_RESPONSE.*` records share the same event code and mask, so an incorrect `MSRValue` can count the wrong request or response class while still building and running. Snoop outcome names also require careful interpretation, especially when distinguishing forwarded, modified, and no-snoop-needed cases.

PEBS and `Data_LA` records depend on hardware and kernel support for precise sampling. Erratum-marked `LONGEST_LAT_CACHE.*` records require caution in metric interpretation. Deprecated records should remain for compatibility but should not be preferred by new metrics. Counter pressure is another risk because many useful cache events are constrained to the four generic core counters and can multiplex in large metric groups.

## Test/Build Signals

Source validation is successful JSON parsing and a 157-record array with ordinary, PEBS, deprecated, erratum-marked, and offcore-MSR records represented correctly. Build validation is successful perf pmu-events generation with accepted `MSRIndex`, `MSRValue`, `PEBS`, `Data_LA`, `AnyThread`, `Deprecated`, and `Errata` fields.

Runtime smoke tests on matching Skylake-X hardware include `perf stat -e L2_RQSTS.MISS,LONGEST_LAT_CACHE.MISS`, `perf stat -e MEM_LOAD_RETIRED.L1_HIT,MEM_LOAD_RETIRED.L3_MISS`, and an offcore check such as `perf stat -e OFFCORE_RESPONSE.DEMAND_DATA_RD.ANY_RESPONSE`. For sampling, a useful signal is successful precise collection with a PEBS event such as `MEM_INST_RETIRED.ALL_LOADS`.
