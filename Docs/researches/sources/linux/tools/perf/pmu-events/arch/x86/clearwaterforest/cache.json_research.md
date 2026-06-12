# Research: sources/linux/tools/perf/pmu-events/arch/x86/clearwaterforest/cache.json

## Purpose

`cache.json` defines 17 Clearwater Forest core PMU aliases for last-level cache references and misses, retired memory uops, load-latency threshold events, and offcore response request classes. It is used by perf to expose cache and load/store behavior for this x86 model.

## Important APIs/data structures

The top-level structure is a JSON array of event objects. Fields include `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, optional `PublicDescription`, and, for some events, `MSRIndex` plus `MSRValue`.

The event families are `LONGEST_LAT_CACHE` (2 entries), `MEM_UOPS_RETIRED` (13), and `OCR` (2). `LONGEST_LAT_CACHE.MISS` and `.REFERENCE` count LLC miss/reference activity. `MEM_UOPS_RETIRED` includes all loads, all stores, store latency, and load-latency thresholds from greater-than-4 cycles through greater-than-2048 cycles. The latency threshold events program `MSRIndex: 0x3F6` with threshold-specific `MSRValue` values and require PEBS according to the descriptions. The `OCR.DEMAND_DATA_RD.ANY_RESPONSE` and `OCR.DEMAND_RFO.ANY_RESPONSE` entries program offcore response filter MSRs `0x1a6,0x1a7`.

## Control flow

There is no executable control flow. Perf's generator consumes each JSON object and records the event programming tuple. At runtime, selecting a cache alias programs the core PMU event selector and, where present, writes the associated MSR filter or load-latency threshold before counting or sampling. The file separates behavior by event names and masks rather than by code branches.

## Dependencies

The file depends on perf's PMU JSON schema, the Clearwater Forest model map, and core PMU support for the named event selectors. The load-latency events depend on PEBS and the `MEC_CR_PEBS_LD_LAT_THRESHOLD` MSR represented by `MSRIndex: 0x3F6`. The OCR events depend on offcore response MSR programming through `0x1a6,0x1a7`.

## Integration points

These aliases integrate with perf's generated x86 event maps and become user-facing cache selectors in `perf list`, `perf stat`, and `perf record`. `MSRIndex`/`MSRValue` fields are critical integration points with the perf code that applies auxiliary filter registers. The cache file also complements `clearwaterforest/memory.json`, which uses OCR filters for L3-miss-specific memory request events.

## Risks

MSR-backed events are more fragile than simple selector/umask aliases: an incorrect threshold or offcore response filter can count a plausible but wrong condition. PEBS-only latency events may not behave as users expect in non-sampling modes or when PEBS is unavailable. Counter constraints differ across entries, with some using `0,1` and others `0,1,2,3,4,5,6,7`, so event groups may fail to schedule or multiplex. Similar load-latency names make threshold copy errors easy to miss.

## Test/build signals

The file should parse as a 17-object JSON array with the expected `LONGEST_LAT_CACHE`, `MEM_UOPS_RETIRED`, and `OCR` families. Build validation should ensure pmu-events generation accepts `MSRIndex` and `MSRValue` fields. Runtime smoke testing on Clearwater Forest hardware should verify basic aliases such as `LONGEST_LAT_CACHE.MISS`, a PEBS threshold alias such as `MEM_UOPS_RETIRED.LOAD_LATENCY_GT_128`, and an OCR alias such as `OCR.DEMAND_DATA_RD.ANY_RESPONSE`.
