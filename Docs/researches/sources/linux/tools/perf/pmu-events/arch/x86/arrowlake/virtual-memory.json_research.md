# Research: sources/linux/tools/perf/pmu-events/arch/x86/arrowlake/virtual-memory.json

## Purpose

`virtual-memory.json` defines 65 Arrow Lake virtual-memory and TLB-related perf events. It covers data-side and instruction-side TLB misses, STLB hits, page-walk starts/completions/pending cycles, page-size-specific walk completions, page-walker cache hits, and TLB flushes.

The table provides the raw event layer for diagnosing translation overhead on Arrow Lake core, atom, and low-power PMUs.

## Important APIs and Data Structures

The top-level structure is a JSON array of event dictionaries. Common fields are `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, `CounterMask`, `SampleAfterValue`, and `Unit`.

The unit split is 28 `cpu_atom`, 20 `cpu_core`, and 17 `cpu_lowpower` entries. Key event families are `DTLB_LOAD_MISSES`, `DTLB_STORE_MISSES`, `ITLB_MISSES`, `ITLB`, `LD_BLOCKS`, `LD_HEAD`, `PAGE_WALKER_LOADS`, and `TLB_FLUSHES`.

Several event names repeat across units with different encodings. For example, `DTLB_LOAD_MISSES.STLB_HIT` appears for all three units, but `cpu_core` uses a different event code and mask from the atom and low-power entries.

## Control Flow

There is no control flow inside the JSON. Perf parses the table during pmu-events generation, registers event descriptors by name and unit, and resolves runtime event selection to the matching PMU unit.

When a user collects one of these events, perf programs the event code, mask, and optional counter mask on compatible hardware. The counts can then be displayed directly or used by higher-level metrics for memory latency and front-end translation bottlenecks.

## Dependencies

The file depends on perf's event encoding support for core PMU fields and on correct Arrow Lake PMU unit enumeration. It also depends on the surrounding Arrow Lake metric files that may reference TLB and page-walk event names.

The public descriptions encode important semantics for demand load, store, and instruction walks, and for 4K, 2M/4M, and 1G page-size buckets. Consumers depend on these distinctions when attributing translation costs.

## Integration Points

This table integrates with `perf list`, `perf stat -e`, and top-down or memory-hierarchy metrics that use TLB counters. It is also an integration point for hybrid scheduling because some events exist on all three Arrow Lake units while others are unit-specific.

The events provide core-side context for uncore memory results. High memory-controller activity with high `DTLB_*` or `ITLB_*` walk counts points to different bottlenecks than bandwidth alone.

## Risks

Unit-specific duplicates are the main risk. A metric that references a name without respecting `Unit` may resolve differently across `cpu_atom`, `cpu_core`, and `cpu_lowpower`.

Page-walk events are easy to overinterpret. Walk-completed counts, walk-pending cycles, and STLB hits are different signals, and some have page-size-specific variants. Wrong descriptions or event masks would produce misleading translation analysis while still passing JSON parsing.

Counter-mask fields also matter for active or pending-cycle style events. A missing or incorrect `CounterMask` can change event semantics from cycles to occurrences.

## Test and Build Signals

Useful checks include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/arrowlake/virtual-memory.json` reports 65 entries.
- Unit counts are 28 `cpu_atom`, 20 `cpu_core`, and 17 `cpu_lowpower`.
- Expected families include `DTLB_LOAD_MISSES`, `DTLB_STORE_MISSES`, `ITLB_MISSES`, `PAGE_WALKER_LOADS`, and `TLB_FLUSHES`.
- Duplicate public names across units should remain unit-qualified in generated tables.
- Perf build generation should catch malformed JSON and unsupported field syntax.
- Runtime smoke tests should verify `perf list` visibility and collection of representative load, store, and instruction TLB events on matching Arrow Lake PMUs.
