# Research: sources/linux/tools/perf/pmu-events/arch/x86/icelakex/other.json

## Purpose

This file defines miscellaneous Ice Lake Xeon PMU event aliases that do not fit the memory-focused event file. It is a JSON array with 5 records: three core power/turbo-license events and two offcore response events for miscellaneous requests and streaming writes.

The events are raw aliases that can be used directly by perf or referenced by derived metrics in `icx-metrics.json`.

## Important APIs and Data Structures

Each event record uses the standard perf PMU event alias fields:

- `EventName`: public alias, including `CORE_POWER.LVL0_TURBO_LICENSE`, `CORE_POWER.LVL1_TURBO_LICENSE`, `CORE_POWER.LVL2_TURBO_LICENSE`, `OCR.OTHER.ANY_RESPONSE`, and `OCR.STREAMING_WR.ANY_RESPONSE`.
- `EventCode` and `UMask`: raw event selector values.
- `Counter`: allowed counter set.
- `SampleAfterValue`: default sampling period.
- `BriefDescription` and `PublicDescription`: user-facing descriptions.
- `MSRIndex` and `MSRValue`: present on the two OCR aliases to configure offcore response filtering.

The three `CORE_POWER.*` events share event code `0x28` and differ by `UMask`, representing license level 0, level 1, and level 2 turbo power-delivery categories. The OCR aliases share event codes `0xB7, 0xBB` and differ by offcore filter values.

## Control Flow

The file is data-only. Perf uses it as follows:

1. Load event aliases for the Ice Lake Xeon PMU table.
2. Resolve a requested alias by `EventName`.
3. Program the event selector from `EventCode` and `UMask`.
4. For OCR aliases, also program the offcore response MSRs from `MSRIndex` and `MSRValue`.
5. Apply counter constraints from `Counter` and use `SampleAfterValue` for sampling defaults.

There are two distinct event families: turbo-license cycle accounting through core power events, and offcore miscellaneous/streaming-write response classification through OCR filters.

## Dependencies

The core power aliases depend on Ice Lake Xeon support for `CORE_POWER` license-level events. Their interpretation is tied to Intel's turbo scheduling and AVX power-license behavior.

The OCR aliases depend on offcore response filter support and correct programming of MSRs `0x1a6` and `0x1a7`. They also depend on perf handling paired `EventCode` values with filter MSR values.

Within the listed subset, `icx-metrics.json` references the `CORE_POWER.LVL*_TURBO_LICENSE` aliases for metrics that explain cycles spent under non-AVX, AVX2, and AVX-512 turbo-license levels.

## Integration Points

These aliases integrate with perf's raw event resolver and scheduler. The turbo-license events provide low-level inputs for power and vector-intensity analysis. The OCR events provide direct counters for miscellaneous offcore requests and streaming writes with any response type.

The file also complements `memory.json`, which contains many additional OCR aliases. Together, the two files define a broader offcore response vocabulary for Ice Lake Xeon.

## Risks

The turbo-license names describe scheduling categories, not necessarily direct instruction mix counters. Interpreting level 1 or level 2 cycles as exact AVX2 or AVX-512 instruction counts would be incorrect.

The OCR aliases depend on opaque MSR filter constants. A typo in `MSRValue` can silently count the wrong response class while remaining syntactically valid.

Counter availability is limited to `0,1,2,3` for all entries in this file. Combining these aliases with other constrained events can produce scheduling conflicts.

Because the file is small, accidental deletion or renaming of a single alias has a proportionally large effect on derived metrics that reference it.

## Test and Build Signals

JSON syntax can be checked with `jq empty sources/linux/tools/perf/pmu-events/arch/x86/icelakex/other.json`.

Perf build validation should confirm these aliases are accepted by the PMU event table generator. Runtime smoke tests on Ice Lake Xeon hardware should verify that `CORE_POWER.LVL0_TURBO_LICENSE`, `CORE_POWER.LVL1_TURBO_LICENSE`, `CORE_POWER.LVL2_TURBO_LICENSE`, `OCR.OTHER.ANY_RESPONSE`, and `OCR.STREAMING_WR.ANY_RESPONSE` can be listed and scheduled, subject to hardware and counter availability.

Derived metric validation should include any power or AVX-license metrics in `icx-metrics.json` that reference the `CORE_POWER.*` aliases.
