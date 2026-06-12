# Research: sources/linux/tools/perf/pmu-events/arch/x86/bonnell/memory.json

## Purpose

`memory.json` defines 19 Bonnell memory-access events for perf. It focuses on misaligned memory references and prefetch activity, including load, store, read-modify-write, split, and bubble variants.

The file helps diagnose memory-access alignment penalties and software or hardware prefetch usage.

## Important APIs and Data Structures

The file is a JSON array of event dictionaries with `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, and `SampleAfterValue`.

The two major families are `MISALIGN_MEM_REF` with 11 entries and `PREFETCH` with 8 entries. Misalignment variants include `LD_SPLIT`, `ST_SPLIT`, `RMW_SPLIT`, and corresponding bubble events. Prefetch variants include hardware prefetch, software prefetch, `PREFETCHNTA`, `PREFETCHT0`, `PREFETCHT1`, `PREFETCHT2`, and `SW_L2`.

## Control Flow

There is no local control flow. Perf generation parses the event dictionaries and emits named aliases. Runtime collection programs the selected event on Bonnell counters and reports counts directly.

## Dependencies

The file depends on the Bonnell PMU's memory-reference event encodings and the generic counter availability described by `counter.json`.

The `.AR` suffix on some events is part of the naming contract and likely distinguishes an architectural-retirement style or precise subset from the non-suffixed event.

## Integration Points

The events integrate with `perf list`, `perf stat`, and memory-performance investigations. They complement `cache.json`, which observes cache hierarchy behavior, and `virtual-memory.json`, which observes TLB and page-walk behavior.

Prefetch events are especially useful when paired with cache-miss or bus-transaction events from neighboring Bonnell files.

## Risks

The main risk is overloading the term "memory" to mean either alignment behavior, prefetch instructions, cache traffic, or TLB behavior. This file only covers misalignment and prefetch; broader memory hierarchy signals live in other files.

Several misalignment entries are close variants, so mask mistakes can confuse split accesses with bubble cycles or load/store/RMW classes.

## Test and Build Signals

Useful checks include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/bonnell/memory.json` reports 19 entries.
- The file contains 11 `MISALIGN_MEM_REF` events and 8 `PREFETCH` events.
- Perf generation should expose all aliases under the Bonnell architecture.
- Runtime smoke testing should collect a representative prefetch event and a representative misaligned reference event on matching hardware.
