# Research: sources/linux/tools/perf/pmu-events/arch/x86/ivybridge/memory.json

## Purpose
This JSON file defines 19 Ivy Bridge core PMU events for memory ordering, precise load-latency thresholds, precise stores, misaligned memory references, offcore DRAM responses, and page walks that miss LLC.

## Important APIs/data structures
The file is a JSON array of event objects. Important fields include `EventName`, `EventCode`, `UMask`, `Counter`, `PEBS`, `MSRIndex`, `MSRValue`, `SampleAfterValue`, `BriefDescription`, and `PublicDescription`. The main families are `MACHINE_CLEARS`, `MEM_TRANS_RETIRED`, `MISALIGN_MEM_REF`, `OFFCORE_RESPONSE`, and `PAGE_WALKS`.

## Control flow
There is no executable flow. Perf parses each event definition and preserves PEBS and offcore-response qualifiers. At runtime, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` events provide thresholded latency sampling/counting, while `OFFCORE_RESPONSE.*.LLC_MISS.DRAM` events require offcore MSR programming using the supplied `MSRIndex` and `MSRValue`.

## Dependencies
The definitions depend on Ivy Bridge core PMU support for memory transaction retirement and offcore response filtering. PEBS-marked events depend on precise event infrastructure. Offcore DRAM events depend on correct MSR filter values and on perf's ability to program those MSRs with the event.

## Integration points
This file integrates with perf memory analysis and the Ivy Bridge derived metrics that estimate DRAM bound behavior, load miss latency, and memory ordering problems. It complements `cache.json` by focusing on DRAM response filters and precise memory-transaction thresholds rather than broad cache traffic.

## Risks
The `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` series uses multiple thresholds with similar names; selecting the wrong threshold changes the latency distribution being measured. Offcore DRAM response events are vulnerable to wrong MSR filter values. PEBS availability and privilege settings can affect whether precise sampling behaves as expected.

## Test/build signals
Signals include valid JSON and successful generated event metadata. Runtime smoke tests on Ivy Bridge should check that `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_128`, `MISALIGN_MEM_REF.LOADS`, and at least one `OFFCORE_RESPONSE.*.LLC_MISS.DRAM` event can be listed and scheduled. PEBS tests should verify precise sampling support where used.
