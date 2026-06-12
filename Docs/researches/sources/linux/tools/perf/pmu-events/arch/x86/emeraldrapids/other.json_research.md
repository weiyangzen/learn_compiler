# Research: sources/linux/tools/perf/pmu-events/arch/x86/emeraldrapids/other.json

## Purpose

`other.json` defines a small set of Emerald Rapids core PMU events that do not fit the larger topical event files. The events cover page-fault assists, hardware interrupt states, streaming write offcore response tracking, and cycles where uncore request queues are full.

This file contributes raw event encodings and metadata to Linux `perf` so users can count these processor behaviors by event name instead of manually programming event codes, unit masks, counter masks, and model-specific registers.

## Important APIs/Data Structures

The file is a JSON array of six event objects. Each object describes one perf PMU event record using standard PMU event fields:

- `EventName`: the symbolic perf event name, such as `HW_INTERRUPTS.RECEIVED`.
- `EventCode`: the architectural or model-specific event select value.
- `UMask`: the unit mask selecting a sub-event where required.
- `Counter`: the programmable counter set that can count the event.
- `CounterMask`: a threshold qualifier, present on `XQ.FULL_CYCLES`.
- `MSRIndex` and `MSRValue`: extra model-specific register programming, present on `OCR.STREAMING_WR.ANY_RESPONSE`.
- `BriefDescription` and `PublicDescription`: short and longer user-facing descriptions.
- `SampleAfterValue`: default sampling period metadata.

The six events are:

- `ASSISTS.PAGE_FAULT`
- `HW_INTERRUPTS.MASKED`
- `HW_INTERRUPTS.PENDING_AND_MASKED`
- `HW_INTERRUPTS.RECEIVED`
- `OCR.STREAMING_WR.ANY_RESPONSE`
- `XQ.FULL_CYCLES`

The hardware interrupt events share `EventCode` `0xcb` with different `UMask` values. `OCR.STREAMING_WR.ANY_RESPONSE` uses event codes `0x2A,0x2B` with `MSRIndex` `0x1a6,0x1a7` and `MSRValue` `0x10800`.

## Control Flow

The file is consumed as data by perf's PMU event loading and table-generation path. There is no executable control flow inside the JSON, but the event records drive how perf programs counters:

1. The Emerald Rapids PMU event set is selected for the running or target CPU model.
2. The event table includes records from `other.json`.
3. A user selects an event by `EventName`.
4. Perf translates the selected name into event select code, unit mask, allowed counters, sampling period, and optional extra MSR programming.
5. The kernel perf event path programs the PMU accordingly and reports counts or samples.

Events with extra fields alter programming behavior. `OCR.STREAMING_WR.ANY_RESPONSE` requires offcore response MSR configuration. `XQ.FULL_CYCLES` uses `CounterMask` `1`, which means the count is qualified by a cycle threshold condition rather than only a raw occurrence.

## Dependencies

This file depends on the perf PMU events JSON schema and on Emerald Rapids hardware event encodings. It also depends on perf's parser understanding comma-separated encodings for fields such as `EventCode`, `MSRIndex`, and `MSRValue`.

The event definitions depend on CPU PMU support for:

- general programmable counters `0` through `7` for assists and interrupts;
- counters `0` through `3` for offcore response and XQ full-cycle events;
- offcore response configuration MSRs for `OCR.STREAMING_WR.ANY_RESPONSE`.

## Integration Points

The event names integrate with perf command-line event selection, for example when a user runs `perf stat -e HW_INTERRUPTS.RECEIVED` on a compatible platform. They may also be used by higher-level perf metrics that refer to raw events by name.

`ASSISTS.PAGE_FAULT` integrates with assist and exception analysis. `HW_INTERRUPTS.*` integrates with interrupt and OS-noise profiling. `OCR.STREAMING_WR.ANY_RESPONSE` integrates with memory/offcore response analysis for streaming stores. `XQ.FULL_CYCLES` integrates with uncore backpressure analysis where the core cannot issue additional requests.

## Risks

The highest risk is incorrect encoding of specialized fields. Offcore response events require matching event codes, MSR indices, and MSR values; a mismatch could produce misleading counts while still parsing successfully.

Another risk is counter availability. Some events are restricted to counters `0` through `3`, while others allow `0` through `7`. Scheduling too many restricted events in one perf command can cause multiplexing or event placement failures.

Descriptions are uneven. Some events only have `BriefDescription` equal to the event name, so generated documentation may be sparse for masked and pending interrupt states.

## Test/Build Signals

Useful validation signals are:

- JSON syntax validation with `jq . sources/linux/tools/perf/pmu-events/arch/x86/emeraldrapids/other.json`.
- PMU event table generation without schema warnings for `MSRIndex`, `MSRValue`, `CounterMask`, or comma-separated event encodings.
- `perf list` output containing the six event names on a build with Emerald Rapids event data.
- Runtime smoke tests such as `perf stat -e HW_INTERRUPTS.RECEIVED` and `perf stat -e XQ.FULL_CYCLES` on compatible hardware, checking that events can be scheduled.
- For `OCR.STREAMING_WR.ANY_RESPONSE`, testing should include a command path that verifies offcore response MSR programming is accepted by the PMU.
