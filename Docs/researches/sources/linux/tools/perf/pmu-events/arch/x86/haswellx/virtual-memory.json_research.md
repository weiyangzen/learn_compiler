# Research: sources/linux/tools/perf/pmu-events/arch/x86/haswellx/virtual-memory.json

## Purpose

This file defines HaswellX core virtual-memory performance events for Linux `perf`. It contains 49 event descriptors for data TLB load/store misses, instruction TLB misses and flushes, extended page table walk cycles, page-walker loads, and TLB flush causes.

The events support analysis of address-translation overhead through symbolic names such as `DTLB_LOAD_MISSES.WALK_COMPLETED_4K`, `ITLB_MISSES.STLB_HIT`, `PAGE_WALKER_LOADS.DTLB_MEMORY`, and `TLB_FLUSH.DTLB_THREAD`.

## Important APIs/Data Structures

Each object is a core PMU event descriptor. Important fields are:

- `EventName`: symbolic event name, grouped under `DTLB_LOAD_MISSES`, `DTLB_STORE_MISSES`, `ITLB`, `ITLB_MISSES`, `EPT`, `PAGE_WALKER_LOADS`, or `TLB_FLUSH`.
- `EventCode`: raw core PMU event selector.
- `UMask`: sub-event selector for page size, walk state, STLB hit, flush type, or page-walker source.
- `Counter`: allowed generic counters, consistently `0,1,2,3`.
- `SampleAfterValue`: default sampling period hint used by perf tooling.
- `Errata`: present on four `PAGE_WALKER_LOADS` events with `HSD25`.
- `BriefDescription` and optional `PublicDescription`: event explanations.

Event family counts are balanced around translation behavior: 10 DTLB load miss entries, 10 DTLB store miss entries, 9 ITLB miss entries, 16 page-walker load entries, 2 TLB flush entries, 1 ITLB flush entry, and 1 EPT walk-cycle entry.

## Control Flow

The file has no executable control flow. Perf uses it as follows:

1. Parse core PMU event records for HaswellX.
2. Generate lookup tables keyed by `EventName`.
3. Resolve user-supplied symbolic names into raw event code and mask pairs.
4. Configure core PMU counters and sampling defaults.
5. Surface errata notes where the generated tooling supports them.

The event taxonomy follows the translation pipeline: first-level DTLB/ITLB misses may hit the second-level TLB, may cause page walks, and may complete for specific page sizes. Page-walker load events then describe where page-walk memory references were satisfied, including cache levels and memory.

## Dependencies

This file depends on perf's core PMU JSON schema and HaswellX model selection. It also depends on the kernel's core PMU support for these event code and mask combinations.

The `Errata` values depend on external HaswellX errata knowledge. They are data annotations here, but their usefulness depends on perf documentation or validation preserving the field.

## Integration Points

Integration points include:

- Perf build-time PMU table generation.
- Perf list and event help output for virtual-memory and TLB events.
- Perf stat/record workflows that sample translation misses and walk duration.
- Higher-level metrics that estimate page-walk cost, STLB hit rate, page-size effects, EPT overhead, and TLB shootdown activity.
- HaswellX core event catalogs in neighboring JSON files, which share the same core counter constraints.

## Risks

Several event families share the same `EventCode` and differ only by `UMask`. For example, DTLB load miss sub-events all use event code `0x08`, while DTLB store miss sub-events use `0x49`. Mask mistakes are therefore hard to detect by schema validation alone.

Page-size names require care. Some events distinguish `1G`, `2M_4M`, and `4K`; consumers should not assume all page sizes are covered by every family. Errata-marked `PAGE_WALKER_LOADS` events may be unreliable or require special interpretation.

Default `SampleAfterValue` values vary by event, so sampling behavior can differ significantly between STLB hit and page-walk events if users rely on defaults.

## Test/Build Signals

The file parsed successfully with `jq` and contains 49 event objects. Field coverage includes `BriefDescription`, `Counter`, `Errata`, `EventCode`, `EventName`, `PublicDescription`, `SampleAfterValue`, and `UMask`. There are four `Errata: HSD25` annotations on page-walker load events. Useful validation signals are PMU table generation success, expected `perf list` entries for TLB families, and no duplicate-name or malformed-mask warnings.

