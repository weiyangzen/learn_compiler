# Research: sources/linux/tools/perf/pmu-events/arch/x86/snowridgex/other.json

## Purpose

This file defines miscellaneous Snow Ridge X perf PMU event metadata that does not fit cleanly into the memory or pipeline categories. It contains 22 JSON event descriptors covering bus-lock behavior, deprecated C0 stall aliases, hardware interrupt states, and a small set of offcore response events for miscellaneous request classes.

The file's role is to expose these events through perf's named event interface while preserving deprecation information and special programming requirements such as edge detection and offcore MSR filters.

## Important APIs/Data Structures

The file is a JSON array of event objects. Common fields include:

- `EventName`: symbolic name, for example `BUS_LOCK.SELF_LOCKS` or `HW_INTERRUPTS.MASKED`.
- `BriefDescription`: short description for list output and documentation.
- `PublicDescription`: longer description where available.
- `EventCode`: raw hardware event select value.
- `UMask`: unit mask for subevents that require one.
- `Counter`: eligible general counters, generally `0,1,2,3`.
- `SampleAfterValue`: default sample period.

Additional fields used in this file are:

- `Deprecated`: marks six compatibility events.
- `EdgeDetect`: marks two bus-lock count events that should use edge detection.
- `MSRIndex` and `MSRValue`: used by the ten `OCR.*` offcore response records.

The event families are six `BUS_LOCK` records, three deprecated `C0_STALLS` aliases, three `HW_INTERRUPTS` records, and ten `OCR` records.

## Control Flow

The file has no executable control flow. Its data-driven use is:

1. perf loads the Snow Ridge X event table.
2. A named miscellaneous event is matched by `EventName`.
3. perf programs `EventCode`, optional `UMask`, optional `EdgeDetect`, counter constraints, and sampling period.
4. For `OCR.*` records, perf also programs the offcore response MSR(s) using `MSRIndex` and `MSRValue`.
5. Deprecated records remain selectable or visible as aliases, while descriptions steer users to newer names.

## Dependencies

The file depends on perf's pmu-events parser supporting standard event metadata plus x86-specific fields for edge detection and offcore response MSRs. It also depends on Snow Ridge X PMU behavior for event code `0x63` bus-lock events, `0xcb` hardware interrupt events, and `0XB7` offcore response events.

The `OCR.*` descriptors depend on MSRs `0x1a6` and `0x1a7`, except outstanding-latency events such as `OCR.ALL_CODE_RD.OUTSTANDING` and `OCR.UC_RD.OUTSTANDING`, which name only `0x1a6`.

## Integration Points

The bus-lock records integrate with perf users who need counts or cycle attribution for accepted locks. `BUS_LOCK.ALL`, `BUS_LOCK.CYCLES_OTHER_BLOCK`, and `BUS_LOCK.CYCLES_SELF_BLOCK` are deprecated, while `BUS_LOCK.BLOCK_CYCLES`, `BUS_LOCK.LOCK_CYCLES`, and `BUS_LOCK.SELF_LOCKS` are the active names.

The interrupt records integrate with low-level latency and interrupt masking analysis through `HW_INTERRUPTS.MASKED`, `HW_INTERRUPTS.PENDING_AND_MASKED`, and `HW_INTERRUPTS.RECEIVED`.

The offcore records integrate with request classes that are miscellaneous rather than core memory miss categories: all code reads with any response or outstanding latency, streaming writes, prefetches, uncached reads/writes, and `OCR.OTHER.ANY_RESPONSE`.

## Risks

The `EdgeDetect` field is significant for bus-lock counting. Dropping it would change semantics from event occurrence counting to cycle or level-style counting. Deprecated bus-lock and C0-stall aliases also create a risk of duplicate or stale event names in generated documentation unless deprecation is surfaced.

For the offcore response records, incorrect `MSRValue` or `MSRIndex` would misprogram the hardware filter. The outstanding events use one MSR index and latency-style descriptions, while any-response events usually use both MSRs; tooling should not assume a uniform OCR shape across all records. `HW_INTERRUPTS.PENDING_AND_MASKED` has a detailed `PublicDescription` with nuanced APIC and interrupt-inhibit semantics, so shortening it could lose important behavioral constraints.

## Test/Build Signals

Validation should confirm the file parses as JSON, contains 22 event records, and preserves required keys for all records. Specific schema checks should verify two `EdgeDetect: "1"` records, ten OCR records with MSR metadata, six deprecated records, and `PublicDescription` coverage for the active bus-lock, interrupt, and OCR records.

Build signals come from successful pmu-events table generation. Runtime or integration checks can use representative names such as `BUS_LOCK.SELF_LOCKS`, `HW_INTERRUPTS.PENDING_AND_MASKED`, `OCR.UC_RD.OUTSTANDING`, and `OCR.STREAMING_WR.ANY_RESPONSE` with `perf list` or event parser tests on the matching architecture.
