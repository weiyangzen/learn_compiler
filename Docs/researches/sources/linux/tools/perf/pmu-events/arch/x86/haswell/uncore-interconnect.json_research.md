# Research: sources/linux/tools/perf/pmu-events/arch/x86/haswell/uncore-interconnect.json

## Purpose

`uncore-interconnect.json` defines Haswell client uncore arbitration/interconnect events. The events measure coherency tracker occupancy and requests, outgoing request tracker occupancy, cycles with outstanding requests, and write request allocation.

## Important APIs/Data Structures

The file is a JSON array of uncore event descriptors. Fields include `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, `BriefDescription`, `PublicDescription`, and optional `CounterMask`. All entries use `Unit: ARB`, marking them as arbitration uncore PMU events. Event names include `UNC_ARB_COH_TRK_OCCUPANCY.All`, `UNC_ARB_COH_TRK_REQUESTS.ALL`, `UNC_ARB_TRK_OCCUPANCY.ALL`, `UNC_ARB_TRK_OCCUPANCY.CYCLES_WITH_ANY_REQUEST`, `UNC_ARB_TRK_REQUESTS.ALL`, and `UNC_ARB_TRK_REQUESTS.WRITES`.

## Control Flow

Perf imports the descriptors into generated uncore event metadata. When selected, an event is scheduled on the ARB PMU unit with the specified event code, mask, counter list, and counter-mask modifier. Occupancy events count queue depth over cycles, while request events count allocations.

## Dependencies

The file depends on Haswell uncore ARB PMU support and perf's uncore routing for `Unit: ARB`. Package-level behavior depends on `PerPkg: 1`, and `CYCLES_WITH_ANY_REQUEST` depends on preserving `CounterMask: 1`.

## Integration Points

These events add interconnect and coherency-tracker visibility to the Haswell perf catalog. They can support metrics and manual analysis of coherent traffic, non-coherent traffic, outstanding request pressure, and memory-system latency symptoms that core events alone cannot explain.

## Risks

Occupancy and request events have different semantics even when event names are similar. Losing the `CounterMask` on `CYCLES_WITH_ANY_REQUEST` would change the meaning from cycles with at least one outstanding request to raw occupancy. Uncore scheduling errors can also produce missing events or duplicate package counts.

## Test/Build Signals

Signals include successful JSON parsing, generated ARB uncore event entries, and `perf list` showing the six `UNC_ARB_*` events. Hardware validation should check that request counters increase under memory traffic and that package-scoped aggregation behaves consistently across CPUs in the same socket.
