# Research: sources/linux/tools/perf/pmu-events/arch/x86/sapphirerapids/other.json

## Purpose
This JSON file contains Sapphire Rapids PMU events that do not fit neatly into the larger cache, memory, frontend, floating-point, or pipeline categories. It covers page-fault assists, hardware interrupt states, streaming write offcore response, and uncore request backpressure cycles.

## Important APIs/data structures
The file is a JSON array of 6 event objects. The common fields are `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `PublicDescription`, and `SampleAfterValue`; one offcore-style event uses `MSRIndex` and `MSRValue`, and `XQ.FULL_CYCLES` uses `CounterMask`.

The event names are `ASSISTS.PAGE_FAULT`, `HW_INTERRUPTS.MASKED`, `HW_INTERRUPTS.PENDING_AND_MASKED`, `HW_INTERRUPTS.RECEIVED`, `OCR.STREAMING_WR.ANY_RESPONSE`, and `XQ.FULL_CYCLES`.

## Control flow
There is no runtime control flow in the file. Perf generation reads the array into event metadata. At runtime, selected events program core PMU counters, and the OCR streaming-write event additionally uses its offcore response filter fields.

## Dependencies
The entries depend on Sapphire Rapids event definitions for assist, interrupt, OCR, and external queue behavior. They also depend on perf support for offcore response MSR programming and counter-mask handling.

## Integration points
`ASSISTS.PAGE_FAULT` can contribute to OS and assist-oriented metrics. The hardware interrupt events integrate with operating-system overhead analysis. `OCR.STREAMING_WR.ANY_RESPONSE` complements streaming-write L3 hit/miss events in cache and memory files. `XQ.FULL_CYCLES` connects core-side performance symptoms to uncore request acceptance backpressure.

## Risks
Because this file is small and mixed-purpose, events here can be overlooked by metric authors looking only at domain-specific files. Interrupt and assist events can be highly workload- and kernel-state-sensitive, so they should not be interpreted as application-only behavior without context. The offcore streaming-write event carries the same MSR filter correctness risk as other OCR events.

## Test/build signals
Build signals are successful JSON parsing and pmu-events generation. Runtime signals include `perf list` exposing all six event names and `perf stat -e ASSISTS.PAGE_FAULT,HW_INTERRUPTS.RECEIVED` accepting the event names on Sapphire Rapids. Metric validation should check that any OS, assist, or streaming-write metric references resolve correctly.
