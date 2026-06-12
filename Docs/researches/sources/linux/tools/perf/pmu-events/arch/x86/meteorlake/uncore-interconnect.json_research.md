# Research: sources/linux/tools/perf/pmu-events/arch/x86/meteorlake/uncore-interconnect.json

## Purpose

This file defines Meteor Lake uncore interconnect events for perf. The events observe data-return occupancy, coherent tracker requests, request tracker entries, and CMI transaction counts for reads, writes, and all traffic.

The file contains seven package-scoped uncore events across the `ARB` and `HAC_ARB` units.

## Important APIs/Data Structures

Each JSON object maps a named uncore alias to a hardware encoding. Important fields are:

- `EventName`: aliases such as `UNC_ARB_DAT_OCCUPANCY.RD`, `UNC_HAC_ARB_TRANSACTIONS.READS`, and `UNC_HAC_ARB_TRK_REQUESTS.ALL`.
- `EventCode`: hardware event selector, including `0x85`, `0x84`, `0x81`, and `0x8A`.
- `UMask`: subevent selector for read, write, all, or data-read variants.
- `Unit`: either `ARB` or `HAC_ARB`.
- `Counter`: counter constraints, with `UNC_ARB_DAT_OCCUPANCY.RD` limited to counter `0` and most HAC_ARB events allowing `0,1`.
- `PerPkg`: `1`, marking package-scope uncore events.
- `Experimental`: present on `UNC_HAC_ARB_COH_TRK_REQUESTS.ALL`, signaling a less stable or less validated event.

## Control Flow

The file is declarative. Perf parses it during event-table generation, associates the aliases with the Meteor Lake uncore interconnect PMUs, and later uses the fields to program the uncore PMU when a user requests an alias. Occupancy-style events are interpreted as cycle-by-cycle counts, while transaction/request events count allocations or CMI transactions.

## Dependencies

The file depends on perf's pmu-events parser, Meteor Lake CPU matching, and kernel-visible uncore PMUs named `ARB` and `HAC_ARB`. The event definitions assume hardware support for the specified counter slots and masks.

## Integration Points

These events integrate with `perf list` and `perf stat` for package-level fabric analysis. They are likely inputs for bandwidth, interconnect utilization, or coherence pressure studies that compare reads, writes, all CMI transactions, and tracker allocation counts.

## Risks

Counter constraints are important because one event is limited to counter `0`; generated tooling or user grouping that ignores this can fail scheduling. The `Experimental` marker should be surfaced or preserved because it affects confidence in `UNC_HAC_ARB_COH_TRK_REQUESTS.ALL`. Similar names for `COH_TRK`, `REQ_TRK`, and `TRK_REQUESTS` are easy to confuse in metrics or documentation.

## Test/Build Signals

Validation signals include clean JSON parsing and generated perf tables preserving `Unit`, `Counter`, `PerPkg`, and `Experimental`. Runtime smoke tests should check that `perf list` exposes all seven aliases and that `perf stat` can schedule representative `ARB` and `HAC_ARB` events on Meteor Lake hardware with the relevant uncore PMUs.
