# Research: sources/linux/tools/perf/pmu-events/arch/x86/ivybridge/virtual-memory.json

## Purpose

This file defines Ivy Bridge core PMU events for virtual-memory translation behavior. The 18 descriptors cover DTLB and ITLB misses, STLB hits, page-walk completion and duration, large-page walks, TLB flushes, ITLB flushes, and EPT walk cycles.

## Important APIs/Data Structures

The file is a JSON array of core event descriptors using `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, and often `PublicDescription` and `SampleAfterValue`. Event families include `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*`, `ITLB.ITLB_FLUSH`, `TLB_FLUSH.*`, and `EPT.WALK_CYCLES`.

## Control Flow

Perf reads the descriptors at build time to generate aliases. At runtime, selecting an alias programs the core PMU for the corresponding translation event. Duration events count cycles spent walking page tables, while completed/miss events count occurrences, so the analysis flow depends on pairing event types intentionally.

## Dependencies

The entries depend on Ivy Bridge PMU definitions for TLB and page-walk events, including support for EPT virtualization-related walks. The perf JSON schema supplies alias generation, while the kernel PMU driver enforces counter availability and model matching.

## Integration Points

These events integrate with virtual-memory, paging, huge-page, and virtualization analysis. They can feed higher-level metrics for memory TLB pressure and can be combined with cache, offcore, and cycle counters to distinguish translation latency from data-cache or DRAM latency.

## Risks

Walk-completed, walk-duration, STLB-hit, and miss-causes-walk events count different parts of the translation path. Large-page-specific events should not be interpreted as all page walks. EPT walk cycles only apply to relevant virtualization contexts. TLB flush counters may reflect OS activity outside the measured workload if system-wide measurement is used.

## Test/Build Signals

Signals include JSON validation, alias generation, `perf list` visibility for DTLB/ITLB/EPT names, and runtime changes under random memory access, huge-page toggles, address-space-switching workloads, and virtualization workloads that exercise EPT translations.
