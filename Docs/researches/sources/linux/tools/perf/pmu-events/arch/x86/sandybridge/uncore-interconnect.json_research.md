# Research: sources/linux/tools/perf/pmu-events/arch/x86/sandybridge/uncore-interconnect.json

## Purpose

This file defines Sandy Bridge ARB uncore interconnect and tracker events. Its nine records cover coherency tracker occupancy and requests, general ARB tracker occupancy and request breakdowns, evictions, writes, and socket clock counting.

## Important APIs and Data Structures

The file uses uncore event objects with `Unit`, `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, and `PerPkg`. All records use `Unit: "ARB"`, matching the ARB counter topology in `counter.json`. Some records add `CounterMask` for occupancy threshold semantics.

Major event families are `UNC_ARB_COH_TRK_OCCUPANCY`, `UNC_ARB_COH_TRK_REQUESTS`, `UNC_ARB_TRK_OCCUPANCY`, `UNC_ARB_TRK_REQUESTS`, and `UNC_CLOCK`.

## Control Flow

The file is declarative. Consumers expose each record as an ARB uncore alias, select the package-scoped ARB PMU, and preserve counter-mask behavior for occupancy-cycle events. `UNC_CLOCK.SOCKET` acts as a socket-level timing/reference event for uncore analysis.

## Dependencies

The file depends on the `ARB` unit declaration in `counter.json`, which lists one fixed counter and two generic counters. It complements `uncore-cache.json` by providing interconnect/tracker pressure rather than CBOX lookup/snoop-response data.

## Integration Points

These events integrate with package-level uncore profiling and socket-level bandwidth/coherency investigations. They can be used alongside core cache/offcore events from `cache.json` and CBOX events from `uncore-cache.json` to separate core demand behavior from uncore interconnect pressure.

## Risks

As with other uncore files, the main risks are unit mismatch and scope confusion. `PerPkg` counts should not be interpreted as per-thread events. Occupancy events with `CounterMask` are sensitive to correct modifier handling. ARB has limited counters, so profiling many tracker events together may require multiplexing.

## Test and Build Signals

The file should parse as a JSON array of nine records. Checks should confirm all records use `Unit: "ARB"`, all `Counter` values fit the ARB unit capacity in `counter.json`, and counter-mask fields are retained for occupancy events during generated metadata tests.
