# Research: sources/linux/tools/perf/pmu-events/arch/x86/graniterapids/other.json

## Purpose
This file defines the miscellaneous Granite Rapids core PMU events that do not fit cleanly into the larger pipeline, cache, memory, or frontend groupings. It is declarative perf metadata for assists, hardware interrupts, streaming-write offcore response counting, and cycles where the core-side request path cannot send more work to the uncore.

The file contains 7 event records. All records are core events rather than uncore `Unit` events, and each entry maps a user-facing `EventName` to hardware selector fields such as `EventCode`, `UMask`, counter constraints, and sampling defaults.

## Important APIs/data structures
The top-level structure is a JSON array of perf pmu-events records. Important fields are:

- `EventName`: symbolic perf alias, including `ASSISTS.HARDWARE`, `ASSISTS.PAGE_FAULT`, `HW_INTERRUPTS.*`, `OCR.STREAMING_WR.ANY_RESPONSE`, and `XQ.FULL_CYCLES`.
- `EventCode` and `UMask`: raw hardware event selector and unit-mask values.
- `Counter`: programmable counter eligibility. Most events can use counters `0,1,2,3,4,5,6,7`; OCR and XQ events are limited to `0,1,2,3`.
- `SampleAfterValue`: default sampling period for events intended for sampling workflows.
- `PublicDescription` and `BriefDescription`: user-visible documentation used by perf list and generated event tables.
- `MSRIndex` and `MSRValue`: used only by `OCR.STREAMING_WR.ANY_RESPONSE` to configure offcore response matching through MSRs `0x1a6,0x1a7`.
- `CounterMask`: used only by `XQ.FULL_CYCLES` to count cycles meeting the threshold condition.

## Control flow
There is no executable control flow in this source. The effective flow is through the perf event-table pipeline:

1. Perf's pmu-events tooling parses the JSON array during table generation.
2. Each object is converted into an event descriptor keyed by `EventName`.
3. At runtime, perf resolves the selected alias for a Granite Rapids CPU.
4. Perf programs the matching event selector, unit mask, allowed counter, and optional MSR filter or counter mask.
5. Counts or samples are reported using the descriptions and default sampling periods from this file.

The records group naturally into three control domains: assist/trap accounting through event `0xc1`, hardware interrupt accounting through event `0xcb`, and request/response pressure through OCR and XQ encodings.

## Dependencies
This file depends on the common Linux perf pmu-events JSON schema and on Granite Rapids core PMU support recognizing the listed event encodings. The OCR event also depends on perf support for offcore response MSR programming because the event is incomplete without `MSRIndex` and `MSRValue`.

The event meanings depend on Intel Granite Rapids PMU semantics for assists, hardware interrupts, offcore response filters, and uncore-request backpressure. The file also relies on surrounding Granite Rapids PMU tables to cover the larger event taxonomy; this file only supplies the miscellaneous subset.

## Integration points
The primary integration point is the generated perf event database for Granite Rapids. Users can select these aliases through perf commands, and perf uses this metadata to constrain counter assignment and program any extra event state.

`ASSISTS.HARDWARE` complements the broader `ASSISTS.ANY` event in `pipeline.json` by isolating hardware assists not counted by more specialized subevents. `OCR.STREAMING_WR.ANY_RESPONSE` integrates with offcore-response handling, while `XQ.FULL_CYCLES` gives pipeline and memory-analysis workflows a signal for uncore request backpressure.

## Risks
The main correctness risk is that valid JSON can still encode the wrong hardware signal. Incorrect `UMask`, `MSRValue`, or counter constraints would lead perf to expose an event that counts the wrong condition or cannot be scheduled on the requested counter.

Descriptions are uneven: several records have terse `BriefDescription` values that repeat the event name, while only four records include `PublicDescription`. That limits user-facing explanation and increases the chance of misinterpretation for interrupt-mask and page-fault events.

`OCR.STREAMING_WR.ANY_RESPONSE` has two event codes and two MSR indexes in comma-separated fields. Consumers must preserve that pairing correctly; treating those values as single scalars would break the offcore response event.

## Test/build signals
Useful validation signals are:

- The file parses as a JSON array with 7 unique `EventName` values.
- Event-code families are limited to `0xc1`, `0xcb`, `0x2A,0x2B`, and `0x2d`.
- OCR metadata includes both `MSRIndex` and `MSRValue`; non-OCR records do not require those fields.
- Counter constraints match the file content: five events use counters `0,1,2,3,4,5,6,7`, and two use `0,1,2,3`.
- Perf pmu-events generation should complete without schema errors, and `perf list` on Granite Rapids should expose the `ASSISTS`, `HW_INTERRUPTS`, `OCR`, and `XQ` aliases.

Because this is declarative hardware metadata, there are no local unit tests. The strongest signal is successful perf event-table generation plus runtime event scheduling on matching hardware.
