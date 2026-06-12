# Research: sources/linux/tools/perf/pmu-events/arch/x86/lunarlake/uncore-interconnect.json

## Purpose

This file defines the Lunar Lake uncore interconnect clock event for perf. It contains a single event, `UNC_CLOCK.SOCKET`, described as a 48-bit fixed counter that counts UCLK cycles.

Unlike the core pipeline files, this is an uncore metadata file. It lets perf expose a socket or package-level clock source for the interconnect PMU rather than a per-thread core event.

## Important APIs/data structures

The file is a JSON array with one event object. Key fields are `EventName: UNC_CLOCK.SOCKET`, `EventCode: 0xff`, `Counter: FIXED`, `PerPkg: 1`, `Unit: SANTA`, and a brief description stating that the 48-bit fixed counter counts UCLK cycles.

The `Counter: FIXED` field distinguishes this from programmable counter events. `PerPkg: 1` marks the event as package-scoped, and `Unit: SANTA` identifies the uncore PMU unit that owns the counter.

## Control flow

There is no executable control flow. Perf reads the event object, registers the symbolic name for the `SANTA` PMU unit, and uses the fixed counter designation when programming or reading the event.

Since only one event exists in this file, there are no intra-file grouping or alias decisions. The key behavior is that event selection should target package-level uncore counting rather than per-core PMU scheduling.

## Dependencies

The file depends on perf's uncore PMU event schema, support for the `SANTA` unit name, and hardware support for the fixed UCLK counter encoded by event code `0xff`. It also relies on perf handling `PerPkg` correctly so that package-level counts are not mistaken for per-thread counts.

## Integration points

The event integrates with perf's uncore event listing and counting paths. It may be used as a denominator or timing signal for uncore interconnect metrics, especially when correlating traffic or occupancy with UCLK cycles.

The file sits beside other Lunar Lake uncore files, so its primary integration boundary is the architecture-specific PMU event table for `arch/x86/lunarlake`.

## Risks

The main risk is unit-name or scope mismatch. If `SANTA` is not recognized by the perf uncore PMU registration path on a target system, the event will list incorrectly or fail to resolve. If `PerPkg` is ignored, users may misinterpret one package-level count as a per-core value.

Another risk is fixed-counter handling. Treating `Counter: FIXED` as a programmable counter list would be wrong and could produce invalid event programming.

## Test/build signals

Useful validation includes JSON parsing, successful perf PMU table generation, and `perf list` showing `UNC_CLOCK.SOCKET` under the expected uncore unit. Hardware validation would confirm that the event can be counted and that the count behaves like a package-level UCLK cycle counter.

For this work item, the file parsed as a one-element JSON array.
