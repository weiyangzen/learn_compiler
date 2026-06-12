# Research: sources/linux/tools/perf/pmu-events/arch/x86/icelakex/cache.json

## Purpose

`cache.json` defines Ice Lake Xeon core PMU events for cache, memory-request, snoop, prefetch, and retired memory-instruction behavior. It gives perf the named encodings needed to observe L1D pressure, L2 request classes, LLC hit/miss sources, offcore request traffic, snoop responses, persistent-memory paths, software prefetches, split/locked accesses, and queue pressure.

## Important APIs and Data Structures

- The file is a JSON array of 128 event objects.
- Standard event fields include `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `PublicDescription`, and `SampleAfterValue`.
- Additional semantic fields include `CounterMask`, `EdgeDetect`, `Data_LA`, `Deprecated`, `MSRIndex`, and `MSRValue`.
- Event families include `CORE_SNOOP_RESPONSE`, `L1D`, `L1D_PEND_MISS`, `L2_LINES_IN`, `L2_LINES_OUT`, `L2_RQSTS`, `L2_TRANS`, `LONGEST_LAT_CACHE`, `MEM_INST_RETIRED`, `MEM_LOAD_RETIRED`, `MEM_LOAD_L3_HIT_RETIRED`, `MEM_LOAD_L3_MISS_RETIRED`, `MEM_LOAD_MISC_RETIRED`, `OCR`, `OFFCORE_REQUESTS`, `OFFCORE_REQUESTS_OUTSTANDING`, `SQ_MISC`, and `SW_PREFETCH_ACCESS`.
- `Data_LA: 1` marks retired memory events where sampled data-linear-address attribution is expected when supported.
- Several `OCR.*` events use `MSRIndex: 0x1a6` with different `MSRValue` filters, so their meaning is not captured by `EventCode` and `UMask` alone.
- `MEM_LOAD_L3_HIT_RETIRED.XSNP_HIT` and `MEM_LOAD_L3_HIT_RETIRED.XSNP_HITM` are marked `Deprecated` and point users toward newer equivalent names.

## Control Flow

This is a declarative event catalog. Perf's PMU event build step parses each record and generates Ice Lake Xeon lookup tables. At runtime, perf maps an event name to the raw event select, umask, counter constraints, optional data-address sampling flag, optional counter-mask or edge-detect qualifiers, and optional MSR filter programming.

The diagnostic flow follows the memory hierarchy and request lifecycle. L1D and fill-buffer events describe near-core pressure, L2 events classify cacheable demand and RFO activity, retired-memory events attribute completed load/store instructions, LLC load events classify hit and miss sources, `OCR.*` and offcore events describe response types beyond the core, and snoop-response events expose coherence behavior. Queue events such as `SQ_MISC.SQ_FULL` and prefetch events fill in pressure from stores and explicit prefetch instructions.

## Dependencies

The file depends on Ice Lake Xeon PMU encodings, the perf x86 PMU JSON schema, and kernel support for core events, offcore-response filtering, and data-address sampling where requested. It also depends on the counter inventory in `icelakex/counter.json`; most core cache events are constrained to counters `0,1,2,3`, while some retired memory events use the core PMU's larger programmable counter set. Metrics in Ice Lake Xeon metric files depend on exact `EventName` strings from this table.

## Integration Points

These events surface through `perf list`, direct `perf stat -e` measurement, `perf record` sampling for supported events, and derived Ice Lake Xeon metrics. They integrate with memory and pipeline metrics that need cache-miss, load-source, fill-buffer, offcore, and NUMA or persistent-memory attribution. `OCR.*` events are especially important integration points because they bridge named perf events to model-specific offcore filter values.

## Risks

The largest correctness risks are auxiliary semantics hidden in non-basic fields. `MSRIndex` and `MSRValue` must be programmed correctly for `OCR.*` events, `Data_LA` events require hardware and kernel sampling support for useful address attribution, and `CounterMask` plus `EdgeDetect` changes a raw count into a threshold or period count. Deprecated names may still resolve but should not be preferred by new metrics. Remote, SNC, PMM, snoop, and HitM classifications are platform-topology-sensitive, so interpretation can be misleading on systems without the corresponding memory or clustering configuration.

## Test and Build Signals

Build signals include valid JSON and successful generated PMU event tables for Ice Lake Xeon. Runtime checks should verify `perf list` includes representative families such as `L1D_PEND_MISS`, `L2_RQSTS`, `MEM_LOAD_RETIRED`, `MEM_LOAD_L3_MISS_RETIRED`, `OCR`, and `OFFCORE_REQUESTS`. Representative `perf stat -e` checks include `L1D.REPLACEMENT`, `L2_RQSTS.ALL_DEMAND_DATA_RD`, `MEM_INST_RETIRED.ALL_LOADS`, `MEM_LOAD_RETIRED.L3_MISS`, and an `OCR.*` event that exercises MSR filtering. Sampling checks should focus on `Data_LA` retired-memory events on Ice Lake Xeon hardware.
