# Research: sources/linux/tools/perf/pmu-events/arch/x86/arrowlake/other.json

## Purpose

`other.json` defines miscellaneous Arrow Lake PMU events that do not fit cleanly into the cache, memory, frontend, or floating-point tables. It includes hardware and page-fault assists, bus-lock accounting, dynamic prefetch throttler levels, streaming-store offcore responses, uncore request queue fullness, and XQ prefetch promotion events.

The file is a JSON array of 21 event descriptors consumed by perf's pmu-events generation pipeline.

## Important APIs and Data Structures

Each descriptor follows the standard perf event schema:

- `EventName`: public event name, including `ASSISTS.HARDWARE`, `ASSISTS.PAGE_FAULT`, `BUS_LOCK.*`, `DYNAMIC_PREFETCH_THROTTLER.LEVEL*_SOC`, `OCR.*STREAMING_WR.ANY_RESPONSE`, `XQ.FULL`, and `XQ_PROMOTION.*`.
- `EventCode` and `UMask`: raw selector values.
- `Unit`: event PMU unit. This file includes `cpu_core`, `cpu_atom`, and `cpu_lowpower`.
- `Counter`: allowed programmable counters.
- `MSRIndex` and `MSRValue`: present on 4 streaming-store offcore response entries.
- `CounterMask`: present on `XQ.FULL`, which counts cycles where the uncore cannot accept more requests.
- `Deprecated`: marks `LBR_INSERTS.ANY` as a deprecated alias to `MISC_RETIRED.LBR_INSERTS`.
- `BriefDescription`, optional `PublicDescription`, and `SampleAfterValue`: display and sampling metadata.

The table has 20 unique event names. The only duplicate event name is `OCR.STREAMING_WR.ANY_RESPONSE`, represented for both atom and core units with different event-code forms.

## Control Flow

There is no executable control flow. Perf handles the data as follows:

1. Parse the JSON array during pmu-events generation.
2. Add each miscellaneous descriptor to the Arrow Lake event map.
3. Resolve user requests or metric references by event name and unit.
4. Program raw selectors, counter masks, and offcore-response MSR filters as needed.
5. Collect counts for assists, locks, prefetch throttling, streaming stores, and XQ backpressure/promotion.

The table groups unrelated low-level phenomena, so the control path is unified only by perf's generic event lookup and PMU programming machinery.

## Dependencies

The file depends on perf's PMU JSON schema, hybrid PMU unit handling, and offcore-response MSR support for `OCR.*STREAMING_WR.*` events. It also depends on perf's compatibility handling for deprecated aliases.

Metrics related to assists, lock contention, prefetch behavior, memory bandwidth, or uncore backpressure can reference these event names.

## Integration Points

User-facing integration is through `perf list`, `perf stat`, and metric formulas. The `BUS_LOCK.*` events help expose lock contention and split-lock behavior. `DYNAMIC_PREFETCH_THROTTLER.*` events expose atom-side SoC prefetch throttling levels. `XQ.FULL` and `XQ_PROMOTION.*` integrate with memory/backpressure analysis.

Offcore streaming-store events integrate with x86 offcore MSR programming. The deprecated `LBR_INSERTS.ANY` entry integrates with older event-name users while pointing to the newer `MISC_RETIRED.LBR_INSERTS` name.

## Risks

This file is a catch-all, so events are easy to overlook when updating related metric groups. For example, lock metrics, assist metrics, and prefetch-throttling metrics may all need events from this single small table.

Offcore streaming-store events rely on exact `MSRValue` filters. Wrong filters can produce counts that look valid but describe a different response class.

Deprecated `LBR_INSERTS.ANY` should not be used for new metrics, but removing it could break existing scripts.

Hybrid behavior is still relevant even in this miscellaneous file. `OCR.STREAMING_WR.ANY_RESPONSE` has both atom and core encodings, and collapsing by `EventName` would lose one.

## Test and Build Signals

Useful signals include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/arrowlake/other.json` reports 21 entries.
- The table has 20 unique event names and covers `cpu_core`, `cpu_atom`, and `cpu_lowpower`.
- 4 entries use `MSRIndex`/`MSRValue`, 1 entry uses `CounterMask`, and 1 entry is deprecated.
- Perf tools generation should parse the mixed miscellaneous events and preserve the deprecated alias.
- Runtime smoke checks on matching hardware would include resolving `ASSISTS.HARDWARE`, `BUS_LOCK.SPLIT_LOCKS`, `DYNAMIC_PREFETCH_THROTTLER.LEVEL0_SOC`, `OCR.STREAMING_WR.ANY_RESPONSE`, and `XQ.FULL`.
