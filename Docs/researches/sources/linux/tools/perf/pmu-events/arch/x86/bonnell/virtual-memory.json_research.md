# Research: sources/linux/tools/perf/pmu-events/arch/x86/bonnell/virtual-memory.json

## Purpose

`virtual-memory.json` defines 15 Bonnell virtual-memory events for perf. It covers data TLB misses, instruction TLB hits/misses/flushes, retired loads that miss the DTLB, and page-walk counts and cycles.

The file supports translation-overhead analysis for Bonnell workloads.

## Important APIs and Data Structures

The file is a JSON array of event dictionaries with `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, `SampleAfterValue`, and optional `PEBS`.

The event families are `DATA_TLB_MISSES`, `ITLB`, `MEM_LOAD_RETIRED`, and `PAGE_WALKS`. Data-side variants distinguish all DTLB misses, load misses, store misses, and L0 DTLB miss classes. Page-walk variants distinguish total walks, data-side walks, instruction-side walks, and cycle counts.

Two entries carry PEBS metadata: `ITLB.MISSES` and `MEM_LOAD_RETIRED.DTLB_MISS`.

## Control Flow

There is no executable control flow. Perf generation converts each dictionary into an event alias. Runtime collection programs the event selector and mask, and PEBS-marked entries can be used for precise sampling where supported.

## Dependencies

The table depends on Bonnell PMU support for TLB and page-walk events, perf alias generation, and PEBS handling. It also depends on the two generic counters described in `counter.json`.

Cache and memory analyses depend on this file to separate translation misses from cache misses or bus traffic.

## Integration Points

The events integrate with `perf list`, `perf stat`, and `perf record` workflows for virtual-memory diagnosis. They complement `cache.json` and `memory.json`: cache events describe data locality, while this file describes address-translation locality and page-walk overhead.

`MEM_LOAD_RETIRED.DTLB_MISS` is an integration point between retired-load analysis and translation analysis, especially because it is PEBS-marked.

## Risks

The main risk is confusing miss counts with page-walk cycle counts. `PAGE_WALKS.WALKS` and `PAGE_WALKS.CYCLES` are related but not interchangeable.

PEBS metadata affects sampling precision. Incorrect PEBS tagging would change the usefulness of attribution for load or instruction TLB misses.

On a two-generic-counter PMU, grouping several TLB events with cache and pipeline events may exceed scheduling capacity.

## Test and Build Signals

Useful checks include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/bonnell/virtual-memory.json` reports 15 entries.
- Expected families are `DATA_TLB_MISSES`, `ITLB`, `MEM_LOAD_RETIRED`, and `PAGE_WALKS`.
- Two entries carry `PEBS` metadata.
- Perf generation should expose the aliases and preserve precise-event metadata.
- Runtime smoke tests should collect a representative DTLB miss event, an ITLB event, and a page-walk event on matching hardware.
