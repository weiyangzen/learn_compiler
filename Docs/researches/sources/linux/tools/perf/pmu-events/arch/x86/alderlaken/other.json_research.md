# Research: sources/linux/tools/perf/pmu-events/arch/x86/alderlaken/other.json

## Purpose
Defines four Alder Lake-N miscellaneous events: LBR insertion activity and OCR full, partial, and aggregate streaming write response events.

## Important APIs/data structures
The top-level structure is a JSON array with 4 entries. 4 entries define raw PMU aliases with `EventName`; representative names include `LBR_INSERTS.ANY`, `OCR.FULL_STREAMING_WR.ANY_RESPONSE`, `OCR.PARTIAL_STREAMING_WR.ANY_RESPONSE`, `OCR.STREAMING_WR.ANY_RESPONSE`. Observed fields are `BriefDescription`, `Counter`, `Deprecated`, `EventCode`, `EventName`, `MSRIndex`, `MSRValue`, `PublicDescription`, `SampleAfterValue`, `UMask`.

## Control flow
Perf imports these as raw aliases and programs their EventCode/UMask encodings when requested. They are not organized into derived metrics in this file.

## Dependencies
Depends on Last Branch Record insertion counting and OCR streaming-write request classification supported by the Alder Lake-N core PMU.

## Integration points
Fills gaps not covered by cache, memory, pipeline, or virtual-memory categories. The OCR streaming-write events can supplement memory bandwidth and store-streaming investigations.

## Risks
The category name is broad, so users may miss these events during discovery. OCR streaming write events should not be confused with demand-read OCR events in memory/cache files.

## Test/build signals
JSON validation and perf list visibility for LBR_INSERTS.ANY and OCR.*STREAMING_WR.* are the primary signals. Runtime testing needs workloads that exercise branch recording or streaming stores.
