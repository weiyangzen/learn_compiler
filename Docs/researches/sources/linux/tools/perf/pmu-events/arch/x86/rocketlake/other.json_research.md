# Research: sources/linux/tools/perf/pmu-events/arch/x86/rocketlake/other.json

## Purpose

`other.json` defines Rocket Lake core PMU events that sit outside the main pipeline, cache, memory, frontend, and floating-point groupings. It is a small catalog with five event records: three `CORE_POWER` license-level cycle events and two `OCR` offcore response events for miscellaneous requests and streaming writes.

The file exists to make specialized power-license and offcore-response events discoverable through perf's generated PMU event tables for Rocket Lake.

## Important APIs and Data Structures

The file is a JSON array of event dictionaries. Every record has `EventName`, `BriefDescription`, `Counter`, `EventCode`, `SampleAfterValue`, and usually `UMask`.

Important fields are:

- `EventName`: perf alias name, including `CORE_POWER.LVL0_TURBO_LICENSE`, `CORE_POWER.LVL1_TURBO_LICENSE`, `CORE_POWER.LVL2_TURBO_LICENSE`, `OCR.OTHER.ANY_RESPONSE`, and `OCR.STREAMING_WR.ANY_RESPONSE`.
- `EventCode` and `UMask`: raw programmable PMU encoding. `CORE_POWER` uses event `0x28` with different umasks, while `OCR` uses event codes `0xB7, 0xBB`.
- `MSRIndex` and `MSRValue`: present on the two `OCR` records and required to program offcore response selection through MSRs `0x1a6,0x1a7`.
- `PublicDescription`: present on the power-license records and describes the AVX/non-AVX turbo license semantics.

## Control Flow

This file has no executable control flow. The practical flow is data driven:

1. Perf's PMU event tooling parses the JSON array.
2. Each dictionary becomes a Rocket Lake event alias.
3. Direct user selections or metrics can resolve the alias to event code, umask, counters, sample period, and optional offcore MSR programming.
4. Runtime perf collection programs the core PMU counters and, for `OCR.*`, the offcore response MSR selector.

The `CORE_POWER` records are parallel variants of one event code and represent mutually comparable license-level buckets. The `OCR` records share the same event code/umask pair but differ by `MSRValue`.

## Dependencies

The file depends on perf's standard x86 PMU JSON schema and x86 offcore-response support for `MSRIndex`/`MSRValue` handling. It also depends on Rocket Lake hardware semantics for core power license levels and offcore response filter encodings.

The `OCR` entries have an implicit dependency on correct MSR programming because the raw event code alone does not identify the filtered request class.

## Integration Points

The records integrate with `perf list`, `perf stat`, and any Rocket Lake metrics or user scripts that name these aliases. The `CORE_POWER` entries are natural inputs for frequency, turbo-license, and AVX throttling analysis. The `OCR` entries integrate with offcore traffic analysis, especially for uncacheable or I/O-like accesses and streaming stores.

The `SampleAfterValue` fields provide default sampling periods when these events are used for sampling workflows.

## Risks

The main correctness risk is losing or corrupting the offcore MSR selector fields. `OCR.OTHER.ANY_RESPONSE` and `OCR.STREAMING_WR.ANY_RESPONSE` have the same `EventCode` and `UMask`, so their distinction depends on `MSRValue`.

The `CORE_POWER` descriptions encode Intel-specific power-license meanings. Mislabeling the license level could cause misleading turbo or AVX analysis even if the counter programming still succeeds.

Because the file is small, omissions are easy to overlook in broad event-table updates.

## Test and Build Signals

Useful validation signals include:

- `jq empty sources/linux/tools/perf/pmu-events/arch/x86/rocketlake/other.json` succeeds.
- The file contains exactly five records.
- Event families are limited to `CORE_POWER` and `OCR`.
- Both `OCR` records preserve `MSRIndex` and distinct `MSRValue` fields.
- Representative aliases are visible in generated perf event lists: `CORE_POWER.LVL0_TURBO_LICENSE`, `CORE_POWER.LVL2_TURBO_LICENSE`, and `OCR.STREAMING_WR.ANY_RESPONSE`.
