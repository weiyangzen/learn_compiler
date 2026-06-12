# Research: sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/other.json

## Purpose
This file defines 126 Cascadelake-X perf PMU event records outside the main pipeline categories. The file mainly covers core power license/throttle events, hardware interrupt counting, and a large set of OCR offcore response events for data reads and prefetch data reads. It is declarative PMU metadata consumed by perf, not executable code.

## Important APIs/data structures
- Top-level data structure: JSON array with 126 event objects.
- Schema fields present in this file are `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `PublicDescription`, `SampleAfterValue`, `MSRIndex`, and `MSRValue`.
- Event families by prefix are `CORE_POWER` with 4 entries, `HW_INTERRUPTS` with 1 entry, and `OCR` with 121 entries.
- `CORE_POWER.*` entries use event code `0x28` and distinguish turbo license levels and throttling by `UMask`.
- `HW_INTERRUPTS.RECEIVED` counts processor hardware interrupts using event code `0xCB`.
- `OCR.*` entries use event codes `0xB7, 0xBB`, MSR indexes `0x1a6,0x1a7`, and model-specific `MSRValue` filters to select offcore request/response combinations.
- Most events target programmable counters `0,1,2,3`; sampling defaults are represented by `SampleAfterValue`.

## Control flow
There is no function-level control flow. The effective flow is perf metadata ingestion: parse the JSON array, convert each object into a PMU event-table entry for the Cascadelake-X CPU map, and later resolve user-supplied names such as `CORE_POWER.THROTTLE` or `OCR.ALL_DATA_RD.ANY_RESPONSE` into hardware event encodings. For OCR events, perf must program both the event selector and the listed offcore response MSR filter values.

## Dependencies
- Depends on valid pmu-events JSON schema fields and x86 perf support for event code, umask, counter, and offcore response MSR programming.
- The `OCR.*` records depend on Cascadelake-X-specific offcore response encodings in `MSRValue`; these encodings are not self-validating from JSON syntax alone.
- Depends on stable `EventName` strings because users and derived metrics may refer to them directly.
- Depends on counter availability and PMU scheduling for the listed programmable counters.

## Integration points
- Integrated into the x86 Cascadelake-X PMU event map through its directory location and event category filename.
- Event names become user-facing selectors for `perf list`, `perf stat -e`, and related perf commands on matching hardware.
- OCR events integrate with perf's offcore response handling because they carry both event selector data and MSR filter data.
- Power license events can be used by higher-level metrics or user investigations that correlate AVX/Turbo behavior with workload performance.

## Risks
- Incorrect `MSRValue` filters can count the wrong offcore response class while passing ordinary JSON validation.
- The repeated OCR naming pattern makes copy/paste mistakes hard to spot; a mismatch between `EventName`, `BriefDescription`, and `MSRValue` would be user-visible and difficult to diagnose from perf output alone.
- Only 5 entries include `PublicDescription`; sparse long descriptions may reduce discoverability for most OCR events.
- The combined event code string `0xB7, 0xBB` and combined MSR index string require parser support for multi-register offcore encodings; formatting changes could break generation or runtime lookup.

## Test/build signals
- `jq` should parse the file as an array with 126 objects, including 121 objects that carry `MSRIndex`.
- The perf PMU event generation path should preserve `MSRIndex` and `MSRValue` fields for OCR records.
- Runtime smoke signals include `perf list` showing `CORE_POWER.*`, `HW_INTERRUPTS.RECEIVED`, and representative `OCR.*` names on Cascadelake-X, plus `perf stat -e` accepting representative power and OCR events without parser errors.
