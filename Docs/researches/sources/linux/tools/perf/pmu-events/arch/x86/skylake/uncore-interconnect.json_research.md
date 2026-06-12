# Research: sources/linux/tools/perf/pmu-events/arch/x86/skylake/uncore-interconnect.json

## Purpose

This JSON file defines Skylake client uncore interconnect and arbiter events for Linux `perf`. The events describe outstanding tracker occupancy, coherent tracker requests, read/write allocation classes, and cycles with requests waiting for memory-controller data return.

The file contains 8 event records, all for the `ARB` uncore unit. It gives perf package-level visibility into traffic outstanding beyond the LLC toward memory-controller paths.

## Important APIs/Data Structures

The top-level structure is a JSON array of event objects. Important fields include `EventName`, `EventCode`, `UMask`, `Counter`, `CounterMask`, `Unit`, `PerPkg`, and `BriefDescription`.

The main families are `UNC_ARB_TRK_OCCUPANCY.*`, `UNC_ARB_COH_TRK_REQUESTS.*`, and `UNC_ARB_TRK_REQUESTS.*`. Occupancy records use event code `0x80`; request allocation records use event codes `0x81` and `0x84`. Most events use `Counter` values `0,1`, while occupancy measurements are constrained to counter `0`. `UNC_ARB_TRK_OCCUPANCY.CYCLES_WITH_ANY_REQUEST` adds `CounterMask: 1` to count cycles with at least one outstanding request.

## Control Flow

There is no procedural control flow. Perf parses this declarative table during pmu-events generation, then runtime event lookup maps names such as `UNC_ARB_TRK_REQUESTS.WRITES` to the ARB unit, code, mask, package scope, and counter restrictions.

The effective measurement flow is event selection, ARB PMU programming, package-level counting, and then optional user-side rate or occupancy interpretation. Occupancy events count outstanding intervals, while request events count allocations, so consumers must choose the correct family for their analysis.

## Dependencies

The file depends on perf support for the Skylake uncore `ARB` PMU unit, package-scoped `PerPkg` events, `CounterMask`, and counter constraints. It also depends on hardware semantics for the arbiter tracker: what qualifies as coherent, non-coherent, data-read, write, and any-request traffic.

Higher-level memory-bandwidth or memory-latency analysis can use these events alongside cache and C-box events, but this file itself only supplies raw uncore event definitions.

## Integration Points

The events integrate with `perf stat -e` and `perf list` for Skylake uncore monitoring. They are natural companions to LLC miss and C-box lookup events because the occupancy interval begins after an LLC miss and lasts until first data return from the memory controller.

`CounterMask` on the cycles-with-request event is an important integration point with perf's generic event encoding: it changes the event from counting every occupancy unit to counting qualifying cycles.

## Risks

The main interpretation risk is mixing occupancy and request-count events. `UNC_ARB_TRK_OCCUPANCY.ALL` and `UNC_ARB_TRK_REQUESTS.ALL` answer different questions, even though both describe memory-controller-directed traffic. Counter constraints are also tight because occupancy records use counter `0`, increasing multiplexing risk in multi-event runs.

Package-level aggregation can hide core-local behavior. The descriptions include traffic from IA cores, processor graphics, and LLC paths, so the counts are not necessarily attributable to one workload thread without isolation.

## Test/Build Signals

Source validation is successful JSON parsing and an 8-record array using the `ARB` unit. Build validation is successful perf pmu-events generation with accepted `CounterMask`, `PerPkg`, and ARB unit metadata.

Runtime smoke tests on matching Skylake hardware include `perf stat -e UNC_ARB_TRK_REQUESTS.ALL,UNC_ARB_TRK_REQUESTS.WRITES` and `perf stat -e UNC_ARB_TRK_OCCUPANCY.CYCLES_WITH_ANY_REQUEST`. A useful scheduling signal is whether perf reports multiplexing when multiple counter-0 occupancy events are requested together.
