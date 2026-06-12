# Research: sources/linux/tools/perf/pmu-events/arch/x86/sandybridge/memory.json

## Purpose

This file defines Sandy Bridge memory-ordering, memory-latency, misalignment, offcore DRAM response, and page-walk LLC-miss events. Its 37 records focus on demand load latency thresholds, precise store sampling, local DRAM miss paths, and memory-ordering machine clears.

## Important APIs and Data Structures

The file uses core event objects with `EventName`, `EventCode`, `UMask`, `BriefDescription`, `SampleAfterValue`, and sometimes `PublicDescription`, `PEBS`, `MSRIndex`, and `MSRValue`. `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` records form a threshold ladder from greater-than-4 through greater-than-512 cycle latency. `OFFCORE_RESPONSE.*` records use MSR filters to distinguish DRAM-related request classes.

The major families are `MACHINE_CLEARS`, `MEM_TRANS_RETIRED`, `MISALIGN_MEM_REF`, `OFFCORE_RESPONSE`, and `PAGE_WALKS`.

## Control Flow

The file itself is declarative. Consumers load each event definition, map raw event selector fields to perf aliases, and program extra MSR filters for offcore response records. The derived control path appears in metrics: memory-related formulas use these aliases with cache, TLB, and pipeline stall events to estimate DRAM, memory latency, and memory-bound behavior.

## Dependencies

This file depends on the Sandy Bridge core counter definitions in `counter.json`. It overlaps conceptually with `cache.json` for offcore response and LLC behavior, and with `virtual-memory.json` for page-walk and TLB causes. Metrics in `snb-metrics.json` depend on memory hierarchy and latency names from these files to compute `tma_memory_bound`, `tma_dram_bound`, `tma_mem_latency`, and related issue groups.

## Integration Points

The `MEM_TRANS_RETIRED` events provide precise latency-threshold aliases for direct profiling. The `OFFCORE_RESPONSE` entries provide DRAM miss aliases that integrate with cache/offcore analysis. The file contributes to metric groups such as `MemoryBound`, `MemoryLat`, `MemoryBW`, `MemOffcore`, and `Offcore`.

## Risks

The offcore records carry the same MSR filter risk as the larger offcore set in `cache.json`: wrong `MSRValue` data can still produce countable events with wrong semantics. Latency-threshold event names must remain exact because the threshold is encoded in the alias name and description, not just in a separate numeric field. PEBS-capable records also require preserving precision metadata for sampling workflows.

## Test and Build Signals

The file should parse as valid JSON with 37 event records. Test signals include presence of `MSRIndex`/`MSRValue` on all offcore DRAM filter records, valid `PEBS` markings on precise memory events, and successful resolution of all memory-related metric expressions in `snb-metrics.json`.
