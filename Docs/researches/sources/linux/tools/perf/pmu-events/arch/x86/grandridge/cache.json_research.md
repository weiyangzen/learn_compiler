# Research: sources/linux/tools/perf/pmu-events/arch/x86/grandridge/cache.json

## Purpose
This JSON array defines 58 Grand Ridge cache and memory hierarchy PMU events. It covers L1 dirty evictions, L2 line states and requests, LLC references and misses, memory-bound stalls, retired memory uops, scheduler blocking, offcore response filters, and one top-down front-end bound signal.

## Important APIs/Data Structures
Records use `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, and `SampleAfterValue`. Twenty records include `Data_LA`. Fifteen records use `MSRIndex` and `MSRValue`, including `OCR` offcore response filters and load-latency threshold selectors. Counter fields are either full generic counter lists `0,1,2,3,4,5,6,7` or restricted `0,1`.

## Control Flow
Simple cache events program event code and mask directly. `OCR` and latency-threshold events require extra MSR programming in addition to the base selector. Consumers must also honor restricted counter placement where only counters `0,1` are listed.

## Dependencies
The file depends on Grand Ridge PMU encodings across event codes such as `0x24`, `0x25`, `0x26`, `0x2e`, `0x34`, `0x35`, `0x51`, `0xB7`, `0xd0`, `0xd1`, and `0xd3`. It has no `MetricExpr` fields; metrics are separate in `grr-metrics.json`.

## Integration Points
This category supplies the cache and memory-event side of Grand Ridge top-down and memory analysis. Names such as `MEM_BOUND_STALLS_LOAD`, `MEM_UOPS_RETIRED`, and `OCR` are likely referenced by metric expressions in the Grand Ridge metrics file.

## Risks
Events mix transaction counts, stall cycles, line-state classifications, and latency thresholds. Treating them as a single unit type will produce invalid ratios. MSR-filtered `OCR` events depend on exact `MSRValue` strings; formatting or truncation changes would alter semantics.

## Test/Build Signals
The file parsed as a JSON array with 58 records. It has 20 `Data_LA` records, 15 MSR-filtered records, no PEBS fields, and sample periods `20003`, `100003`, `200003`, and `1000003`.
