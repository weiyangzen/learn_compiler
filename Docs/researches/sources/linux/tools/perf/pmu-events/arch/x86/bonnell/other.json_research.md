# Research: sources/linux/tools/perf/pmu-events/arch/x86/bonnell/other.json

## Purpose

`other.json` defines 55 miscellaneous Bonnell events for perf. It covers front-side bus transaction classes, bus queue state, snoop behavior, interrupt masking, EIST transitions, hardware interrupts, segment register loads, and thermal trips.

The file captures platform and bus-observation events that do not fit cleanly into cache, front-end, pipeline, memory, floating-point, or virtual-memory categories.

## Important APIs and Data Structures

The file is a JSON array of event dictionaries with `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, and `SampleAfterValue`.

Major event families include `BUS_TRANS_*`, `BUS_*_DRV`, `EXT_SNOOP`, `CYCLES_INT_MASKED`, `SNOOP_STALL_DRV`, `BUSQ_EMPTY`, `BUS_DATA_RCV`, `BUS_IO_WAIT`, `EIST_TRANS`, `HW_INT_RCV`, `SEGMENT_REG_LOADS`, and `THERMAL_TRIP`.

Many bus events have `.ALL_AGENTS` and `.SELF` or `.THIS_AGENT` variants, making agent scope part of the event identity.

## Control Flow

There is no executable control flow. Perf's pmu-events generator converts the entries into Bonnell event aliases. At runtime, the selected event's code and mask are programmed on a generic counter, and perf reports the count.

## Dependencies

The table depends on Bonnell PMU support for bus and platform events and on perf's alias generator. It also depends on correct interpretation of agent scope suffixes, since all-agent and self-only events answer different questions.

Counter capacity is constrained by the Bonnell PMU metadata in `counter.json`.

## Integration Points

These events integrate with `perf list`, `perf stat`, and system-level performance analysis on Bonnell. They complement cache events by showing external bus transaction pressure and snoop activity.

Interrupt masking and thermal events integrate with OS and platform diagnostics rather than pure application instruction-flow analysis.

## Risks

The highest risk is scope confusion. `.ALL_AGENTS`, `.SELF`, and `.THIS_AGENT` variants can look interchangeable but count different participants.

Bus transaction families also have many close masks for read, writeback, invalidate, I/O, prefetch, and power-management traffic. Mask drift would produce plausible but wrong data.

Some events are platform-condition signals, such as thermal trips or EIST transitions, so zero counts can mean either no activity or lack of relevant platform behavior during the run.

## Test and Build Signals

Useful validation includes:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/bonnell/other.json` reports 55 entries.
- Expected families include `BUS_TRANS_*`, `EXT_SNOOP`, `CYCLES_INT_MASKED`, and `SNOOP_STALL_DRV`.
- Perf generation should parse all aliases and preserve scope suffixes in event names.
- Runtime smoke tests should verify event listing and collection of a representative bus transaction event on Bonnell hardware.
