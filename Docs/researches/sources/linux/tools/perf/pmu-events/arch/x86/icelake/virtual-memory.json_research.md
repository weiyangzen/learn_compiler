# Research: sources/linux/tools/perf/pmu-events/arch/x86/icelake/virtual-memory.json

## Purpose

`virtual-memory.json` defines Ice Lake client core PMU events for address-translation behavior. It gives perf named encodings for DTLB, ITLB, second-level TLB, page-walk, and TLB-flush activity so users and metrics can diagnose translation misses separately for loads, stores, and instruction fetches.

## Important APIs and Data Structures

- The file is a JSON array of 22 event objects.
- Each event object uses perf PMU event fields such as `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `PublicDescription`, and `SampleAfterValue`.
- `Counter` is restricted to programmable core counters `0,1,2,3` for every event in this table.
- `CounterMask` is present on the `*.WALK_ACTIVE` events, where it qualifies the count as cycles with at least one page miss handler active.
- Event families are `DTLB_LOAD_MISSES`, `DTLB_STORE_MISSES`, `ITLB_MISSES`, and `TLB_FLUSH`.
- The page-walk completion events split by page size for 4K, 2M/4M, and 1G pages where the hardware encoding exposes that distinction.

## Control Flow

This file has declarative control flow only. During the perf build, the PMU event tooling parses the JSON and emits event tables for the Ice Lake CPU model. At runtime, perf resolves names such as `DTLB_LOAD_MISSES.WALK_COMPLETED_4K` or `ITLB_MISSES.STLB_HIT` into raw event select, umask, counter mask, and counter restriction settings before programming the core PMU.

The conceptual diagnostic flow starts with high-level miss or flush events, then narrows the source: load, store, or instruction-side misses; STLB hits versus completed walks; active/pending page walks; and page-size-specific completed walks. `WALK_ACTIVE` events are cycle-style events, while `WALK_COMPLETED` and `STLB_HIT` entries are occurrence counts.

## Dependencies

The definitions depend on Ice Lake client PMU encodings and perf's x86 JSON event schema. The event names are part of the contract consumed by `perf list`, direct `perf stat -e` usage, and any Ice Lake metrics that reference virtual-memory events. The counter restrictions depend on the Ice Lake core PMU counter inventory declared elsewhere in the same PMU event database.

## Integration Points

These events integrate with perf's generated PMU event tables and surface as named events under Ice Lake in `perf list`. They are useful with `perf stat` for aggregate TLB pressure and with sampling where the kernel and hardware can attribute relevant events. They also complement cache, frontend, and memory events: instruction TLB misses can explain frontend starvation, while data TLB walks can explain load/store latency independent of cache-hit state.

## Risks

The main risk is treating all entries as simple counts. `WALK_ACTIVE` uses `CounterMask: 1` and reports cycles with page-walk activity, not the number of walks. Page-size split events are only meaningful when the page size classification matches the workload and operating-system mappings. If an event name changes, any metric formula or script using that symbolic name breaks even when the raw `EventCode` and `UMask` are unchanged. Counter restriction mistakes would also affect event grouping and multiplexing decisions.

## Test and Build Signals

Build signals include valid JSON syntax and successful perf PMU event table generation for Ice Lake. Runtime signals include `perf list` showing the `DTLB_LOAD_MISSES`, `DTLB_STORE_MISSES`, `ITLB_MISSES`, and `TLB_FLUSH` events, and representative `perf stat -e` runs resolving events such as `DTLB_LOAD_MISSES.WALK_COMPLETED`, `ITLB_MISSES.WALK_ACTIVE`, and `TLB_FLUSH.STLB_ANY`. Workloads with large sparse data sets, instruction-cache stress, or frequent address-space changes should move the corresponding counters in plausible directions.
