# Research: sources/linux/tools/perf/pmu-events/arch/x86/jaketown/uncore-memory.json

## Purpose

This file defines 51 Jaketown integrated memory controller (`iMC`) uncore PMU events. The events cover DRAM command counts, memory-controller clock ticks, refresh and precharge activity, ECC corrections, major-mode residency, power states, throttling, preemption, and read/write pending queue behavior.

The table lets perf expose named aliases for memory-channel behavior. It is intended for package-level memory bandwidth, latency, page policy, power-state, and queue-pressure analysis.

## Important APIs/Data Structures

The data structure is a JSON array of perf event objects:

- `EventName`: alias such as `UNC_M_ACT_COUNT`, `UNC_M_CAS_COUNT.RD`, `UNC_M_MAJOR_MODES.WRITE`, `UNC_M_POWER_CKE_CYCLES.RANK3`, `UNC_M_RPQ_OCCUPANCY`, or `UNC_M_WPQ_WRITE_HIT`.
- `EventCode`: hardware selector for most events. `UNC_M_CLOCKTICKS` omits it and is described as an uncore fixed counter.
- `UMask`: selector for grouped events, including CAS read/write variants, refresh modes, major modes, rank-specific CKE/throttle variants, preemption, and page close/page miss precharge counts.
- `Counter`: always `0,1,2,3`, so all listed events are marked usable on the four counters.
- `Unit`: always `iMC`.
- `PerPkg`: always `1`.
- `BriefDescription` and optional `PublicDescription`: user-visible event text.

Important families include `UNC_M_CAS_COUNT.*` for DRAM CAS commands, `UNC_M_MAJOR_MODES.*` for read/write/partial/isochronous mode cycles, `UNC_M_POWER_*` for memory power and throttling states, `UNC_M_PRE_COUNT.*` for precharge causes, and `UNC_M_RPQ_*` / `UNC_M_WPQ_*` for read and write pending queues.

## Control Flow

There is no code control flow. Perf's event processing flow is data driven:

1. Parse the JSON array during PMU event table generation.
2. Bind each alias to the Jaketown `iMC` PMU unit.
3. Convert `EventCode` and `UMask` into raw event encodings.
4. Register all events as package-scoped via `PerPkg`.
5. Surface descriptions in event listing/help output.

Metric derivation happens outside the file. For example, the description for `UNC_M_ACT_COUNT` explains that page misses can be derived by subtracting page-miss precharges from activates, and occupancy events can be paired with insert or cycle events to infer queue behavior.

## Dependencies

This file depends on perf's pmu-events schema and the Jaketown `iMC` uncore PMU implementation. It also depends on the hardware exposing per-channel DRAM command, queue, rank, and power-state counters matching these event codes.

The data assumes DRAM-controller concepts such as activates, CAS, precharge, refresh, ECC correction, read major/write major mode, rank CKE state, self-refresh, and read/write pending queues.

## Integration Points

Perf integrates this file into the generated event database for Jaketown. Users should see aliases in `perf list`, and tools can use them in `perf stat` to monitor memory-controller events.

This file integrates analytically with virtual-memory and interconnect events. TLB walk pressure from `virtual-memory.json` may translate into memory reads, while QPI/interconnect pressure from `uncore-interconnect.json` may explain remote memory or coherency traffic. The file also overlaps conceptually with memory-power tracking because it includes iMC power-state and throttle counters.

## Risks

Some related events share the same `EventCode` with different `UMask` values. The CAS, major-mode, rank CKE, and throttle families rely on correct masks; a mask error can turn a bandwidth or power-state measurement into a different subevent.

Several events are channel or rank sensitive, but the metadata is package-scoped and does not describe the runtime PMU instance naming. Users must select the correct iMC instance/channel in perf.

Occupancy counters and cycles-not-empty counters are not simple transaction counts. They need careful normalization against clock ticks or insert counts to avoid incorrect latency or queue-depth conclusions.

ECC events are only meaningful with ECC DRAM devices, as stated in the public description.

## Test/Build Signals

The JSON parses with `jq`, contains 51 records, and all records use `Unit: iMC`, `PerPkg: 1`, and `Counter: 0,1,2,3`.

Build validation should include pmu-events generation and representative alias lookup for `UNC_M_CLOCKTICKS`, `UNC_M_CAS_COUNT.RD`, `UNC_M_POWER_CKE_CYCLES.RANK0`, `UNC_M_RPQ_INSERTS`, and `UNC_M_WPQ_OCCUPANCY`.

Runtime smoke tests on matching hardware should check that fixed-clock, CAS, queue, and power aliases can be opened by perf and that rank-specific masks are preserved as distinct events.
