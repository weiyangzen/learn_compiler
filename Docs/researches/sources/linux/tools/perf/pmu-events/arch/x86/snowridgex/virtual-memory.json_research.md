# Research: sources/linux/tools/perf/pmu-events/arch/x86/snowridgex/virtual-memory.json

## Purpose

This JSON file defines Snow Ridge X core PMU events for translation, page-walk, EPT, and memory-uop behavior. It gives perf named access to DTLB, ITLB, second-level TLB, page-miss-handler, and extended-page-table activity.

## Important APIs and Data Structures

The file is an array of 31 event records. Key fields include `EventName`, `EventCode`, `UMask`, `Counter`, `PEBS`, `Data_LA`, `SampleAfterValue`, `BriefDescription`, and `PublicDescription`. Event families include `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `EPT.*`, `ITLB.FILLS`, `ITLB_MISSES.*`, `LD_BLOCKS.STORE_FORWARD`, and `MEM_UOPS_RETIRED.*`. Several events are PEBS-capable or carry data linear-address sampling through `Data_LA`.

## Control Flow

During perf table generation, each JSON record becomes a selectable named event. At runtime, perf programs the event selector and umask into a core PMU counter, optionally enabling PEBS/data-address sampling when the record advertises it. Counter families split by operation and page size: load/store DTLB misses count STLB hits, completed walks, pending walks, and specific 4K, 2M/4M, or 1G page sizes.

## Dependencies

These definitions depend on Snow Ridge X core PMU encodings and on perf's support for PEBS and data linear-address fields. They also depend on shared terminology between event names and the hardware page-walk structures: DTLB, ITLB, STLB, PMH, PDE cache, and EPT levels.

## Integration Points

The file integrates with perf workflows that diagnose virtual-memory overhead, page-size choices, instruction-fetch translation misses, store-forwarding stalls, and virtualization translation overhead. It complements Snow Ridge X memory-controller uncore events by separating translation stalls and page-walk activity from external memory traffic.

## Risks

Page-walk counts are easy to overinterpret without considering page size, STLB hit behavior, and speculative execution. PEBS/data-address sampling availability is event-specific and may be constrained by the platform or sampling mode. EPT counters are useful mainly under virtualization; on non-virtualized workloads they may be absent or quiet.

## Test/Build Signals

Build validation should confirm all records parse and contain valid event selectors. Runtime signals include `perf list` exposing the DTLB, ITLB, EPT, and memory-uop names; `perf stat` showing higher walk counts under TLB-stress workloads; and sampling tests accepting the PEBS/data-address-capable events where the platform supports them.
