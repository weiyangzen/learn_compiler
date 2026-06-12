# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwell/uncore-interconnect.json

## Purpose

`uncore-interconnect.json` is the Broadwell uncore PMU event table for arbitration and tracker activity in the interconnect path. It defines 7 package-level aliases for ARB unit request allocation and occupancy.

These events help perf users study outstanding core-originated traffic, coherent and non-coherent request pressure, DirectData reads, write transactions, and cycles with requests waiting for data from the memory controller.

## Important APIs and Data Structures

The file is a JSON array of 7 event dictionaries. Every entry includes `EventName`, `EventCode`, `UMask`, `Counter`, `PerPkg`, and `Unit`.

The event families are:

- `UNC_ARB_COH_TRK_REQUESTS.ALL`, counting coherent tracker entries allocated.
- `UNC_ARB_TRK_REQUESTS.*`, counting outgoing tracker request allocations for all traffic, DirectData reads, and writes.
- `UNC_ARB_TRK_OCCUPANCY.*`, counting occupancy cycles or occupied entries for all requests and DirectData reads.

All entries use `Unit` `ARB` and are marked `PerPkg` `1`. One event, `UNC_ARB_TRK_OCCUPANCY.CYCLES_WITH_ANY_REQUEST`, adds `CounterMask` `1` to count cycles with at least one outstanding request.

## Control Flow

There is no executable control flow. Perf reads the JSON as declarative uncore alias metadata.

At runtime, perf resolves the alias to the ARB uncore unit, programs the listed `EventCode` and `UMask`, applies `CounterMask` where present, and reports counts at package scope.

## Dependencies

The file depends on Broadwell uncore ARB PMU support and on perf preserving `Unit`, `PerPkg`, and `CounterMask` metadata. Because these are uncore events, they depend on package topology and uncore PMU driver availability rather than per-thread core PMU support.

The event meanings depend on Broadwell's tracker model for core outgoing entries, coherent/non-coherent traffic, DirectData mode, writes, and memory-controller data returns.

## Integration Points

These aliases integrate with memory-system and interconnect analysis. They complement `uncore-cache.json` CBox lookup events and `memory.json` offcore response events by showing pressure in the ARB tracker rather than core-side request classification or LLC state.

Metrics can use request counts and occupancy counts together to estimate interconnect pressure or outstanding request duration. The `CYCLES_WITH_ANY_REQUEST` event is especially useful as a coarse busy-cycle signal.

## Risks

The main risk is confusing occupancy counts with request counts. `UNC_ARB_TRK_OCCUPANCY.*` counts cycle-weighted occupancy, while `UNC_ARB_TRK_REQUESTS.*` counts allocations. Mixing them without normalization can lead to wrong latency or pressure conclusions.

The `CounterMask` on `CYCLES_WITH_ANY_REQUEST` is important. Removing it would no longer mean cycles with at least one request outstanding.

As with other uncore events, package scope and multiplexing need care when comparing against per-thread core events or workload-local measurements.

## Test and Build Signals

Useful checks include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/broadwell/uncore-interconnect.json` reports 7 entries.
- All 7 entries include `PerPkg` and `Unit`, and all use `Unit` `ARB`.
- Exactly one entry has `CounterMask`, matching `UNC_ARB_TRK_OCCUPANCY.CYCLES_WITH_ANY_REQUEST`.
- Perf generation should expose aliases such as `UNC_ARB_TRK_REQUESTS.ALL`, `UNC_ARB_TRK_OCCUPANCY.ALL`, and `UNC_ARB_COH_TRK_REQUESTS.ALL`.
