# Research: sources/linux/tools/perf/pmu-events/arch/x86/pantherlake/virtual-memory.json

## Purpose

`virtual-memory.json` defines Panther Lake PMU events for translation lookaside buffer misses, page walks, and related virtual-memory stalls. It gives Linux `perf` named events for DTLB load misses, DTLB store misses, ITLB misses, and atom-side load blocks caused by DTLB misses.

The file covers both `cpu_core` and `cpu_atom` units, so it is part of Panther Lake's hybrid PMU event database.

## Important APIs/Data Structures

The file is a JSON array of 34 event objects. The primary fields are `EventName`, `EventCode`, `UMask`, `Counter`, `CounterMask`, `BriefDescription`, optional `PublicDescription`, `SampleAfterValue`, and `Unit`.

Major event families are:

- `DTLB_LOAD_MISSES`: load-side STLB hits, page-walk starts, active walk cycles, pending walks, and completed walks by page size.
- `DTLB_STORE_MISSES`: store-side equivalents for STLB hits and page walks.
- `ITLB_MISSES`: instruction-side STLB hits and page walks.
- `LD_BLOCKS.DTLB_MISS`: atom-side load blocking due to DTLB misses.

The core PMU uses event codes such as `0x11`, `0x12`, and `0x13` for ITLB, load DTLB, and store DTLB miss families. The atom PMU uses different encodings such as `0x08`, `0x49`, and `0x85`. Several `WALK_ACTIVE` events use `CounterMask: 1` to count cycles with at least one page-miss handler busy.

## Control Flow

There is no executable control flow in the file. Perf consumes it as metadata:

1. Event generation includes the Panther Lake virtual-memory catalog.
2. A selected `DTLB_*`, `ITLB_*`, or `LD_BLOCKS.*` name resolves to the correct unit-specific encoding.
3. Perf schedules the event on the listed counters for `cpu_core` or `cpu_atom`.
4. Runtime counts are used directly or combined into TLB miss, page-walk, and memory-bound metrics.

Events with the same symbolic name can appear once for `cpu_core` and once for `cpu_atom`, so resolution depends on the PMU unit as well as the name.

## Dependencies

This file depends on the perf PMU JSON schema, Panther Lake core and atom TLB event encodings, and kernel perf support for hybrid x86 PMU units. It also depends on perf correctly handling threshold-style cycle events via `CounterMask`.

The semantics depend on hardware definitions of DTLB, STLB, ITLB, PMH, and page-size-specific walk completion masks. Some events include page walks that end with or without faults, so consumers must not assume every completed walk corresponds to a successful translation.

## Integration Points

The events integrate with `perf list`, `perf stat`, sampling, and virtual-memory or top-down metric formulas. They are natural inputs to TLB miss rate, page-walk pressure, frontend instruction translation, data translation, and memory-bound analysis.

The file also complements cache and memory event files: cache misses describe data movement, while these events describe address-translation misses and page-walk activity that can explain stalls independent of cache locality.

## Risks

The main risk is mixing core and atom semantics. Same-named events can use different event codes, masks, and descriptions; using the wrong `Unit` can misprogram the PMU or produce misleading counts.

Another risk is confusing walk count events with walk cycle or occupancy events. `WALK_COMPLETED`, `WALK_PENDING`, and `WALK_ACTIVE` answer different questions, and `CounterMask: 1` changes the interpretation from raw occurrences to cycles meeting a threshold.

Descriptions for load and store STLB hits should be treated carefully because similar language appears across families. Downstream documentation or metrics should preserve the load/store distinction from `EventName`.

## Test/Build Signals

Useful validation includes `jq .` syntax checks, successful perf PMU event table generation, and `perf list` showing representative `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*`, and `LD_BLOCKS.DTLB_MISS` events. Runtime smoke tests on Panther Lake should compare 4 KiB-page workloads, large-page workloads, and instruction-footprint-heavy workloads to ensure the expected page-walk and STLB-hit events move on the intended PMU unit.
