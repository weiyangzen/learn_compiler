# Research: sources/linux/tools/perf/pmu-events/arch/x86/haswell/virtual-memory.json

## Purpose

`virtual-memory.json` defines Haswell client PMU events for TLB misses, page walks, EPT walks, ITLB flushes, and page-walker load sources. It provides named counters for demand load/store translation behavior, instruction translation behavior, and page-table-walk memory hierarchy hits.

## Important APIs/Data Structures

The file is a JSON array of event descriptors. Important fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, `PublicDescription`, and optional `Errata`. Event families include `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `EPT.WALK_CYCLES`, `ITLB.*`, `ITLB_MISSES.*`, and `PAGE_WALKER_LOADS.*`.

## Control Flow

Perf converts the descriptors into generated Haswell event tables. At runtime, selecting a virtual-memory event programs the core PMU with the event code and unit mask for the requested translation or page-walker subevent. Threshold-like or duration events use the listed sample period hints for sampling defaults.

## Dependencies

The descriptors depend on Haswell TLB and page-walker event encodings, perf's core PMU support, and accurate counter constraints. Derived Haswell metrics use these events to categorize memory TLB, fetch latency, and page-walk bottlenecks.

## Integration Points

This file connects hardware translation events to perf users and metric formulas. It complements memory and frontend events by distinguishing DTLB load misses, DTLB store misses, ITLB misses, second-level TLB hits, completed walks by page size, and page-walker data-source levels.

## Risks

TLB event names are closely related, so mask mistakes can swap load, store, instruction, page-size, or walk-completion meanings. Page-walker load events distinguish DTLB, EPT DTLB, and EPT ITLB sources; incorrect naming or masks would mislead virtualization and memory-hierarchy analysis. Errata-tagged events need careful interpretation.

## Test/Build Signals

Signals include successful JSON parsing, generated event metadata, and `perf list` exposing DTLB, ITLB, EPT, and page-walker events. Runtime checks should include workloads that trigger data TLB misses, instruction TLB misses, and page walks, plus metric checks for Haswell top-down TLB categories.
