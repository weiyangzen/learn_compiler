# Research: sources/linux/tools/perf/pmu-events/arch/x86/grandridge/frontend.json

## Purpose
This JSON array defines five Grand Ridge front-end PMU events. It covers branch address clears, retired front-end ITLB misses, instruction-cache accesses and misses, and microcode sequencer busy time.

## Important APIs/Data Structures
Records use `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, and `SampleAfterValue`. Event families are `BACLEARS`, `FRONTEND_RETIRED`, `ICACHE`, and `MS_DECODED`.

## Control Flow
A consumer programs one of the event code and mask pairs on generic counters `0,1,2,3,4,5,6,7`. The file does not include PEBS or MSR fields, so all behavior is expressed through the base event selector fields.

## Dependencies
The descriptors depend on Grand Ridge PMU encodings `0x80`, `0xc6`, `0xe6`, and `0xe7`. They are separate from the top-down front-end breakdown events in `pipeline.json` and metric formulas in `grr-metrics.json`.

## Integration Points
This file supplies direct front-end event counters for Grand Ridge. `FRONTEND_RETIRED.ITLB_MISS` and `ICACHE.MISSES` integrate naturally with metric groups for instruction fetch latency and bandwidth in the metrics file.

## Risks
Only `ICACHE.ACCESSES` and `ICACHE.MISSES` are present, so hit counts must not be assumed unless separately available. `MS_DECODED.MS_BUSY` is a busy-time signal, not a count of decoded instructions.

## Test/Build Signals
The file parsed as a JSON array with 5 records. All records target generic counters `0,1,2,3,4,5,6,7`; sample periods are `200003` and `1000003`.
