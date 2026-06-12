# Research: sources/linux/tools/perf/pmu-events/arch/x86/rocketlake/uncore-interconnect.json

## Purpose

`uncore-interconnect.json` defines Rocket Lake package-level uncore interconnect events for the ARB unit. It contains eight records that describe request tracker allocations and occupancy for coherent and non-coherent traffic, including data-read occupancy and request counts.

These records expose traffic and occupancy signals outside the core PMU, complementing core pipeline and memory events with package-scoped interconnect visibility.

## Important APIs and Data Structures

The file is a JSON array of uncore event dictionaries. Common fields are `EventName`, `BriefDescription`, `Counter`, `EventCode`, `UMask`, `Unit`, and `PerPkg`.

Important field values include:

- `Unit`: all records use `ARB`, identifying the uncore arbiter/interconnect PMU unit.
- `PerPkg`: all records use `1`, marking package-level scope.
- `Counter`: records use ARB counters `0`, `1`, or `0,1`.
- `Experimental`: present on five occupancy or read-specific records.

Event families include `UNC_ARB_COH_TRK_REQUESTS`, `UNC_ARB_DAT_OCCUPANCY`, `UNC_ARB_REQ_TRK_OCCUPANCY`, `UNC_ARB_TRK_OCCUPANCY`, and `UNC_ARB_TRK_REQUESTS`.

## Control Flow

This file is declarative. Perf uses it through uncore event alias generation:

1. Parse the ARB event dictionaries.
2. Generate package-scoped uncore aliases for the Rocket Lake ARB unit.
3. Resolve user event selections to uncore event code, umask, and counter constraints.
4. Program the package uncore PMU rather than a per-thread core PMU.
5. Report counts or occupancy-cycle values.

The occupancy records count valid entries over cycles, while request records count allocated entries. Users need to interpret those classes differently.

## Dependencies

The file depends on Rocket Lake uncore ARB PMU support in perf and kernel PMU exposure. The `PerPkg` scope depends on perf handling package-level aggregation correctly.

The `Experimental` marker is an important dependency for downstream tooling and users because it signals events whose semantics or reliability may be less stable than ordinary documented counters.

## Integration Points

The aliases integrate with `perf list` and `perf stat` uncore event collection on Rocket Lake systems. They can support analysis of coherent request pressure, data-return occupancy, request tracker occupancy, and total outgoing request allocations.

The file integrates conceptually with memory and offcore core events by providing package-level interconnect context for traffic initiated by cores.

## Risks

Scope is the primary risk. These events are package-level uncore events, not per-thread or per-core counters. Treating them as core-local can produce misleading attribution.

Counter constraints are narrow: several records are restricted to counter `0` or `1`. Incorrect scheduling could fail or multiplex unexpectedly.

Experimental records should be handled carefully in documentation, metrics, and automated analysis because their behavior may be less stable or less broadly validated.

## Test and Build Signals

Useful validation signals include:

- `jq empty sources/linux/tools/perf/pmu-events/arch/x86/rocketlake/uncore-interconnect.json` succeeds.
- The file contains eight records.
- All records have `Unit: ARB` and `PerPkg: 1`.
- Five records include `Experimental: 1`.
- Representative aliases should appear in generated uncore listings: `UNC_ARB_TRK_REQUESTS.ALL`, `UNC_ARB_TRK_OCCUPANCY.RD`, and `UNC_ARB_DAT_OCCUPANCY.ALL`.
