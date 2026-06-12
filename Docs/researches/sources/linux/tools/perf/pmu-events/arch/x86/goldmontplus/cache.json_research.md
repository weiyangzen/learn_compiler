# Research: sources/linux/tools/perf/pmu-events/arch/x86/goldmontplus/cache.json

## Purpose
This JSON array defines 101 Goldmont Plus cache and memory-access PMU events. It covers L1 data replacement, L2 rejects, LLC references and misses, retired load/store memory uops, load latency thresholds, and a large offcore-response matrix.

## Important APIs/Data Structures
Standard event records use `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, and `SampleAfterValue`. Some records add `PEBS` and `Data_LA` for precise memory attribution. The 80 `OFFCORE_RESPONSE` records add `MSRIndex` and `MSRValue`, usually targeting `0x1a6` and `0x1a7`, to encode request and response filters beyond the base `0xB7` event.

## Control Flow
The file is declarative. Simple events map directly to event code and mask. Offcore events require an additional configuration step: the event selector uses `EventCode`/`UMask`, while `MSRIndex`/`MSRValue` program the response filter. Load-latency records using `MSRIndex` `0x3F6` program latency thresholds.

## Dependencies
The descriptors depend on Goldmont Plus core PMU counters `0,1,2,3` and on special MSR programming for offcore and latency-filtered events. Event families include `MEM_LOAD_UOPS_RETIRED`, `MEM_UOPS_RETIRED`, `LONGEST_LAT_CACHE`, and `OFFCORE_RESPONSE`.

## Integration Points
This file is the Goldmont Plus cache category. It feeds memory hierarchy analysis, precise load analysis, and offcore request classification. Its event names are also likely building blocks for metrics that compare demand loads, RFOs, prefetches, snoops, L2 hits, and L2 misses.

## Risks
Most records share a small number of event codes, especially `0xB7`, so `MSRValue` is essential to distinguish offcore semantics. Events with `Data_LA` should not be treated as equivalent to non-address-capable counters. Some records count per-cycle outstanding time rather than transaction counts, so ratios must match counter semantics.

## Test/Build Signals
The file parsed as a JSON array with 101 records. It contains 14 `PEBS` records, 14 `Data_LA` records, and 80 MSR-filtered records. Sample periods are `100007` and `200003`.
