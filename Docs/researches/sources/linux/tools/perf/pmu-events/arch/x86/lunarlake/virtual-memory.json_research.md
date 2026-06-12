# Research: sources/linux/tools/perf/pmu-events/arch/x86/lunarlake/virtual-memory.json

## Purpose

This file defines Lunar Lake PMU events for virtual-memory translation behavior. It covers DTLB load misses, DTLB store misses, ITLB misses, page-walk completion and pending cycles by page size, STLB hits, page-walker cache hits, TLB flushes, and load stalls caused by DTLB misses.

The events give perf named access to translation overhead diagnostics on both `cpu_core` and `cpu_atom` PMUs.

## Important APIs/data structures

The file is a JSON array of 48 event objects. Most objects use the standard perf PMU event fields: `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `BriefDescription`, `PublicDescription`, and `SampleAfterValue`. Some cycle-active variants use `CounterMask: 1`.

Important event families are `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*`, `ITLB.FILLS`, `LD_BLOCKS.DTLB_MISS`, `LD_HEAD.DTLB_MISS`, `LD_HEAD.DTLB_MISS_AT_RET`, `PAGE_WALKER_LOADS.DTLB_L1_HIT`, `PAGE_WALKER_LOADS.DTLB_L2_HIT`, and `TLB_FLUSHES.STLB_ANY`.

The file contains paired core and atom entries for many concepts. Atom entries commonly use event codes such as `0x08`, `0x49`, and `0x85`, while core entries use related but different codes such as `0x12`, `0x13`, and `0x11`.

## Control flow

There is no procedural flow in the JSON. Perf parses the array, registers the event names for the appropriate PMU units, and translates selected names into event code, unit mask, counter mask, and counter constraints.

The data model separates loads, stores, and instruction fetches. For each class, the event set distinguishes STLB hits, page walks, completed walks, pending walks, active walk cycles, and page-size-specific completed walks. This separation is what enables downstream analysis to identify whether translation cost comes from data loads, stores, or instruction fetches.

## Dependencies

The file depends on Lunar Lake virtual-memory PMU encodings and perf's hybrid PMU unit support for `cpu_core` and `cpu_atom`. It also depends on the perf event schema preserving `CounterMask` for active-cycle events and preserving duplicate event names by PMU unit.

The meanings depend on architecture concepts such as DTLB, ITLB, STLB, PMH, PDE cache, EPT walks, and page sizes. Higher-level metrics that use these events must account for speculative behavior, page faults included in completed walks, and the distinction between occurrence counts and per-cycle pending counts.

## Integration points

The events integrate with perf's event listing and counting paths and with memory-bound or frontend-bound metric formulas. `DTLB_LOAD_MISSES.*` and `DTLB_STORE_MISSES.*` support data-side translation analysis; `ITLB_MISSES.*` supports instruction-fetch translation analysis; `LD_HEAD.*` and `LD_BLOCKS.*` connect translation misses to load-buffer stalls; and `TLB_FLUSHES.STLB_ANY` connects OS or address-space activity to TLB invalidation pressure.

These events can also support compiler and runtime investigations where layout, page size, working-set size, or code locality affects translation behavior.

## Risks

The main risk is confusing counts with cycles. `WALK_PENDING` counts outstanding walks each cycle, while `WALK_COMPLETED` counts completed walks. `WALK_ACTIVE` uses `CounterMask: 1` to count cycles with at least one active page walk. Derived metrics must not mix these without normalization.

Another risk is core/atom mismatch. Several names are repeated across units with different encodings and sometimes different descriptions. The store atom `DTLB_STORE_MISSES.STLB_HIT` public description mentions a demand load, which looks like a copy/paste wording risk even if the event name and brief description are store-oriented.

## Test/build signals

Useful checks include `jq` parsing, perf PMU event generation, and `perf list` output for all virtual-memory events under Lunar Lake PMUs. Hardware validation can use workloads with large working sets, explicit huge pages, or instruction-cache pressure to verify that page-walk and STLB-hit events move in expected directions.

For this work item, `jq` parsed the file and reported 48 event objects.
