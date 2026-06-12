# Research: sources/linux/tools/perf/pmu-events/arch/x86/sierraforest/other.json

## Purpose

This file defines a small set of Sierra Forest PMU events that do not fit the larger cache, memory, frontend, floating-point, or pipeline groups. It contains two events: `LBR_INSERTS.ANY` for last-branch-record insertion activity and `OCR.STREAMING_WR.ANY_RESPONSE` for streaming-write offcore response counting.

## Important APIs/data structures

The top-level structure is a JSON array of two event objects. Fields include `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, and optional `PublicDescription`. The offcore response event includes `MSRIndex` and `MSRValue`; one entry carries `Deprecated` metadata.

## Control flow

There is no direct control flow. Perf's pmu-events generator parses these entries into Sierra Forest event metadata. At runtime, symbolic selection of either event flows through perf's event resolver and kernel perf_event programming, with the offcore response entry also requiring its MSR filter.

## Dependencies

The file depends on Sierra Forest PMU encodings, perf's standard JSON event schema, and kernel support for last-branch-record and offcore-response event programming. The `OCR.*` entry depends on correct MSR filter semantics for streaming-write response tracking.

## Integration points

The events integrate with `perf list`, branch-record diagnostics, and memory traffic analysis that specifically needs streaming-write response counts. They complement the larger pipeline and memory files without overloading those categories with miscellaneous events.

## Risks

One of the two entries is marked `Deprecated`, so downstream users should check whether a replacement exists before using it in new scripts. The offcore response entry has the same MSR-programming risk as other `OCR.*` events. Because this file is small, omissions or misplaced events may be harder to notice in broad category testing.

## Test/build signals

Build signals are valid JSON and successful inclusion in generated Sierra Forest event tables. Runtime signals include `perf list` visibility for both event names and a clear deprecated marker where applicable. The `OCR.STREAMING_WR.ANY_RESPONSE` event should be smoke-tested for MSR filter programming on supported systems.
