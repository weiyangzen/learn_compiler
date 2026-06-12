# Research: sources/linux/tools/perf/pmu-events/arch/x86/grandridge/other.json

## Purpose
This JSON array defines two Grand Ridge miscellaneous PMU events. It includes a deprecated LBR insert alias and an offcore response filter for streaming writes.

## Important APIs/Data Structures
Records use `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, and `SampleAfterValue`. `LBR_INSERTS.ANY` is marked `Deprecated`. `OCR.STREAMING_WR.ANY_RESPONSE` uses `MSRIndex` and `MSRValue` to configure the offcore response filter.

## Control Flow
The deprecated LBR alias programs a normal event selector if retained for compatibility. The OCR streaming-write event programs base event `0xB7` with mask `0x1` plus the listed `0x1a6,0x1a7` MSR filter.

## Dependencies
The file depends on Grand Ridge PMU event codes `0xe4` and `0xB7`, and on offcore response MSR configuration for streaming-write classification.

## Integration Points
The streaming-write event can support memory bandwidth or I/O-style write analysis alongside cache and memory OCR events. The LBR alias points users toward the newer `MISC_RETIRED.LBR_INSERTS` naming found in the pipeline category.

## Risks
Deprecated aliases can create duplicate user-facing events if not hidden or marked clearly. The OCR event's meaning is carried mostly by `MSRValue`; losing that field would reduce it to a generic offcore response selector.

## Test/Build Signals
The file parsed as a JSON array with 2 records. One record is deprecated, one uses MSR filters, and both target generic counters `0,1,2,3,4,5,6,7`.
