# Research: sources/linux/tools/perf/pmu-events/arch/x86/alderlake/other.json

## Purpose

`other.json` contains Alder Lake PMU events that do not fit cleanly into the cache, memory, front-end, floating-point, pipeline, or uncore files. It covers hardware and page-fault assists, core power license levels, LBR insertion accounting, streaming-write offcore response events, and execution queue full cycles.

The file contains 11 records and 10 unique event names. It is small, but it includes MSR-backed offcore events and one deprecated event, so it still participates in important compatibility and metric workflows.

## Important APIs and Data Structures

The file is a JSON array of event dictionaries with standard fields `EventName`, `BriefDescription`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, and `Unit`.

Optional fields used here include:

- `PublicDescription`: longer explanation for selected assists or power license events.
- `MSRIndex` and `MSRValue`: used for `OCR.*STREAMING_WR.*` offcore response events.
- `CounterMask`: used for qualified-cycle events such as `XQ.FULL_CYCLES`.
- `Deprecated`: marks `LBR_INSERTS.ANY`.

The event families are `ASSISTS`, `CORE_POWER`, `LBR_INSERTS`, `OCR`, and `XQ`.

## Control Flow

This file is data only. Perf uses it through the same pmu-events flow as the other Alder Lake event files:

1. Parse JSON during PMU table generation.
2. Generate aliases under `cpu_core` or `cpu_atom`.
3. Resolve direct event selections or metric references at runtime.
4. Program raw event encodings and any required offcore MSR selectors.
5. Report counts or feed them into derived metrics.

The duplicate `OCR.STREAMING_WR.ANY_RESPONSE` record must be interpreted in its unit and encoding context.

## Dependencies

The file depends on hybrid PMU support for `cpu_core` and `cpu_atom`. Its offcore response records depend on the same x86 MSR selector support used by cache and memory `OCR.*` events.

Core power license events may be referenced by power or frequency-throttling analysis metrics. Assist events can feed broader pipeline or machine-assist analysis. `LBR_INSERTS.ANY` depends on compatibility behavior because it is marked deprecated.

## Integration Points

The records integrate with `perf list` and direct `perf stat` collection. `CORE_POWER.LICENSE_*` entries integrate with power-license and frequency-limit analysis. `ASSISTS.*` entries integrate with pipeline assist diagnostics.

The `OCR.*STREAMING_WR.*` records integrate with offcore response programming and memory-write analysis. `LBR_INSERTS.ANY` integrates with branch tracing diagnostics but should be treated as a compatibility alias because it is deprecated.

## Risks

The file's small size makes accidental omission easy to miss. Removing it would lose specialized events that may only be referenced by a few metrics or expert workflows.

Offcore streaming-write events rely on exact `MSRValue` masks. A mask error can misclassify full, partial, or combined streaming writes.

Deprecated `LBR_INSERTS.ANY` should not be introduced into new metrics without checking its replacement path, but removing it could break existing user commands.

## Test and Build Signals

Useful checks include:

- `jq empty sources/linux/tools/perf/pmu-events/arch/x86/alderlake/other.json` succeeds.
- The file contains 11 records and 10 unique event names.
- Units are limited to `cpu_core` and `cpu_atom`.
- One record is marked deprecated.
- Representative aliases include `ASSISTS.HARDWARE`, `CORE_POWER.LICENSE_1`, `OCR.STREAMING_WR.ANY_RESPONSE`, and `XQ.FULL_CYCLES`.
- Perf generation should preserve the offcore MSR metadata and deprecated marker.
