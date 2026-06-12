# Research: sources/linux/tools/perf/pmu-events/arch/x86/ivytown/memory.json

## Purpose

This file defines Ivytown memory ordering, load-latency, misalignment, and offcore memory response PMU events. Its 41 descriptors cover memory-ordering machine clears, retired load latency thresholds, misaligned load/store references, and offcore response classes for local DRAM, remote DRAM, remote HITM, remote forwarding, and remote cache responses.

## Important APIs/Data Structures

The file is a JSON array of event descriptors using `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `PublicDescription`, `SampleAfterValue`, `PEBS`, `MSRIndex`, and `MSRValue`. Major families are `MACHINE_CLEARS.MEMORY_ORDERING`, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*`, `MISALIGN_MEM_REF.*`, and `OFFCORE_RESPONSE.*`.

## Control Flow

Perf generates aliases from the descriptors. Runtime selection programs normal event fields for machine-clear, latency, and misalignment events. Offcore response entries also require programming an offcore response MSR with `MSRValue`, which filters the response source and snoop category counted by the base event.

## Dependencies

The file depends on Ivytown PMU definitions, PEBS behavior for retired memory transactions, and offcore-response MSR encoding. It also depends on cache and metric files that combine these event names with LLC hit/miss and top-down memory formulas.

## Integration Points

These events integrate with memory-latency analysis, NUMA/local-versus-remote studies, misalignment checks, and memory-ordering diagnostics. They are referenced by top-down memory metrics and complement `cache.json` by emphasizing transaction latency thresholds and remote/offcore response sources.

## Risks

Load-latency threshold events are overlapping categories unless formulas intentionally account for threshold semantics. Offcore response `MSRValue` filters are model-specific and easy to misinterpret. Remote response classes depend on system topology and may require appropriate NUMA placement to validate. PEBS availability affects sampling behavior for precise latency events.

## Test/Build Signals

Signals include valid JSON, generated aliases preserving PEBS and MSR fields, `perf list` visibility for `MEM_TRANS_RETIRED.*`, `MISALIGN_MEM_REF.*`, and memory `OFFCORE_RESPONSE.*`, plus runtime counts that respond to local DRAM, remote NUMA, misaligned access, and memory-ordering stress workloads.
