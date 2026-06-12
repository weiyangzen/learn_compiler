# Research: sources/linux/tools/perf/pmu-events/arch/x86/alderlake/uncore-other.json

## Purpose

`uncore-other.json` defines a single Alder Lake uncore event outside the interconnect and memory-controller files: `UNC_CLOCK.SOCKET`. It exposes a package-level UCLK cycle counter for perf users and metrics that need an uncore clock denominator.

The file contains one record, scoped per package with `PerPkg: 1`.

## Important APIs and Data Structures

The file is a JSON array with one event dictionary:

- `EventName`: `UNC_CLOCK.SOCKET`.
- `BriefDescription`: identifies it as a 48-bit fixed counter for UCLK cycles.
- `EventCode`: `0xff`.
- `Counter`: `FIXED`.
- `Unit`: `CLOCK`.
- `PerPkg`: `1`.

There is no `UMask`, `SampleAfterValue`, or programmable counter list because this is a fixed uncore clock counter.

## Control Flow

This file has no executable control flow. Perf uses it by generating a package-scoped uncore alias, mapping the alias to the `CLOCK` unit, and reading the fixed UCLK counter when users or metrics request `UNC_CLOCK.SOCKET`.

Because it is fixed-counter metadata, the `Counter: FIXED` field is part of the event contract.

## Dependencies

The file depends on perf support for Alder Lake uncore clock PMUs, fixed uncore counters, and package-scoped `PerPkg` handling. Metrics can use this event as a denominator for uncore frequency or activity rates.

## Integration Points

The event integrates with `perf list` and `perf stat` uncore event selection. It also integrates with SoC or uncore metrics that normalize activity by uncore clock cycles.

The `Unit: CLOCK` field distinguishes this event from ARB and iMC uncore events in neighboring files.

## Risks

The primary risk is mishandling fixed-counter semantics. Treating `UNC_CLOCK.SOCKET` as a programmable event could make scheduling fail or collect the wrong source.

Package scope also matters. A socket-level UCLK count should not be interpreted as per-core or per-thread activity.

The file's single-entry shape can expose parser assumptions. Code that expects every uncore file to have many events, umasks, or programmable counters would mishandle this valid table.

## Test and Build Signals

Useful checks include:

- `jq empty sources/linux/tools/perf/pmu-events/arch/x86/alderlake/uncore-other.json` succeeds.
- The file contains exactly one event record.
- The event is `UNC_CLOCK.SOCKET` with `Unit: CLOCK`, `Counter: FIXED`, and `PerPkg: 1`.
- Perf generation should preserve the fixed-counter marker.
- Runtime smoke checks should show `UNC_CLOCK.SOCKET` in uncore event listings on matching Alder Lake systems.
