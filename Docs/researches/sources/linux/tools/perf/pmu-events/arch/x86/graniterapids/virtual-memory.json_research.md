# Research: sources/linux/tools/perf/pmu-events/arch/x86/graniterapids/virtual-memory.json

## Purpose

This file defines Granite Rapids core virtual-memory PMU events for Linux perf. It is a JSON array of 20 descriptors for TLB and page-walk behavior across demand loads, demand stores, and instruction fetches.

The purpose is to expose DTLB, ITLB, STLB, and Page Miss Handler activity through documented perf aliases.

## Important APIs/Data Structures

Each event descriptor contains:

- `EventName`: aliases under `DTLB_LOAD_MISSES`, `DTLB_STORE_MISSES`, or `ITLB_MISSES`.
- `EventCode`: `0x12` for load-side DTLB misses, `0x13` for store-side DTLB misses, and `0x11` for ITLB misses.
- `UMask`: selects STLB hits, page-walk activity, completed walks, or page-size-specific completed walks.
- `Counter`: always `0,1,2,3`.
- `CounterMask`: used on `.WALK_ACTIVE` events to count cycles with at least one active page walk.
- `SampleAfterValue`: `100003` for all entries.
- `BriefDescription` and `PublicDescription`: all entries have public descriptions.

The event families are `DTLB_LOAD_MISSES` with 7 entries, `DTLB_STORE_MISSES` with 7 entries, and `ITLB_MISSES` with 6 entries.

## Control Flow

There is no executable control flow. Perf resolves event names to their event code, unit mask, counter mask where applicable, and sampling period. Users choose between event variants that count STLB hits, cycles with PMH activity, completed page walks, page-size-specific walks, or pending walks.

The load and store families mirror each other closely. The instruction-fetch family omits a 1G page completed-walk variant in this file while retaining all-size, 2M/4M, 4K, active, pending, and STLB-hit forms.

## Dependencies

This file depends on perf's core PMU event schema and Granite Rapids core PMU support for the listed TLB event codes. It uses standard event fields and does not specify a `Unit`, so it relies on the architecture/model mapping to associate these events with the core PMU.

Correct use depends on hardware definitions of DTLB, ITLB, STLB, PMH, page sizes, and completed versus pending page walks.

## Integration Points

The descriptors integrate with perf's Granite Rapids event table for core PMU aliases. They are consumed by `perf list`, `perf stat`, and sampling workflows that diagnose translation overhead, page-walk pressure, and instruction/data TLB locality.

`SampleAfterValue` provides default sampling guidance for perf record-style usage, while `CounterMask` on active-walk events changes the event from an occurrence-style count into a cycle-counting threshold.

## Risks

The `.WALK_ACTIVE` and `.WALK_PENDING` load/store entries share `UMask: 0x10` but differ by `CounterMask`, so tools that ignore `CounterMask` could conflate cycle and occupancy meanings. Page walks can complete with or without a fault, so these events should not be interpreted as fault counts.

The file has no `Experimental` or `Errata` fields, but absence of those fields does not guarantee identical behavior across all steppings or firmware configurations.

## Test/Build Signals

The file is valid JSON and contains 20 descriptors, all with `PublicDescription`. Build signals are successful pmu-events parsing and generated table compilation. Runtime signals include `perf list` showing `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, and `ITLB_MISSES.*` on Granite Rapids, plus `perf stat` accepting representative STLB-hit, walk-active, and walk-completed aliases.
