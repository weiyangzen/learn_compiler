# Research: sources/linux/tools/perf/pmu-events/arch/x86/icelake/other.json

## Purpose

This file defines five Ice Lake PMU events that do not fit the larger frontend, memory, or pipeline categories. The events cover AVX/turbo license level cycles and miscellaneous offcore response classes for other requests and streaming writes.

## Important APIs/Data Structures

The top-level structure is a JSON array of event records. The common event keys are `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `PublicDescription`, and `SampleAfterValue`. The two `OCR.*` records additionally use `MSRIndex` and `MSRValue` for offcore response filtering.

The defined names are `CORE_POWER.LVL0_TURBO_LICENSE`, `CORE_POWER.LVL1_TURBO_LICENSE`, `CORE_POWER.LVL2_TURBO_LICENSE`, `OCR.OTHER.ANY_RESPONSE`, and `OCR.STREAMING_WR.ANY_RESPONSE`. The core-power family shares `EventCode` `0x28` and separates license levels by `UMask`; the OCR family shares `EventCode` `0xB7, 0xBB`, `UMask` `0x1`, and offcore MSR programming.

## Control Flow

Perf parses each record and exposes the named event. When selected, the event setup path programs the core event code/umask or, for `OCR.*`, the offcore MSR filter as well. There is no local branching or procedural logic in the file.

## Dependencies

The core-power events depend on Ice Lake support for turbo license PMU encoding. The `OCR.*` entries depend on the same offcore response machinery used by memory events, including `MSRIndex` `0x1a6,0x1a7`. Metrics in `icl-metrics.json` can reference these raw events directly or indirectly when analyzing power, vector intensity, offcore traffic, or streaming-store behavior.

## Integration Points

The file integrates with perf event lookup and display under the Ice Lake model. The license-level events support analysis of AVX/SSE instruction mix effects on turbo scheduling. The `OCR.STREAMING_WR.ANY_RESPONSE` event can support write-streaming or non-temporal-store diagnostics, while `OCR.OTHER.ANY_RESPONSE` captures miscellaneous uncacheable or I/O-like traffic.

## Risks

The category is small but contains two different programming models: simple core events and offcore-response events with MSR filters. Treating all records as simple event-code/umask pairs would break the OCR entries. License-level semantics are workload and microarchitecture specific, so descriptions should stay aligned with Ice Lake behavior rather than reused blindly for other CPUs.

## Test/Build Signals

`jq` parses the file successfully as a five-entry array. Build checks should ensure the event names appear in generated tables. Runtime smoke tests can use one `CORE_POWER.LVL*_TURBO_LICENSE` event and one `OCR.*` event, with special attention to whether the offcore event can be scheduled with other MSR-filtered events.
