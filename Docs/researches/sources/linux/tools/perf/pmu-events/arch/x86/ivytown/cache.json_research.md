# Research: sources/linux/tools/perf/pmu-events/arch/x86/ivytown/cache.json

## Purpose

This file defines Ivytown core cache, L1/L2, lock, offcore, and memory-uop PMU events. Its 118 descriptors cover L1D replacements and pending misses, L2 requests and lines, lock cycles, LLC hit/miss classes, retired memory uops, offcore requests, offcore response filters, outstanding request occupancy, and store-queue behavior.

## Important APIs/Data Structures

The file is a JSON array of core event descriptors with `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, and often `PublicDescription`, `SampleAfterValue`, `CounterMask`, `AnyThread`, `PEBS`, `MSRIndex`, and `MSRValue`. Major families include `L1D.*`, `L1D_PEND_MISS.*`, `L2_RQSTS.*`, `L2_TRANS.*`, `LONGEST_LAT_CACHE.*`, `MEM_LOAD_UOPS_RETIRED.*`, `MEM_LOAD_UOPS_LLC_HIT_RETIRED.*`, `MEM_LOAD_UOPS_LLC_MISS_RETIRED.*`, `MEM_UOPS_RETIRED.*`, `OFFCORE_REQUESTS*`, `OFFCORE_RESPONSE.*`, and `SQ_MISC.*`.

## Control Flow

Perf generation converts each descriptor into an alias and retains special fields used by the PMU programming path. Runtime selection programs normal event-code and unit-mask pairs for most events. `OFFCORE_RESPONSE.*` entries additionally program offcore response MSRs through `MSRIndex` and `MSRValue`, so the alias resolves to both a PMU event and a filter value.

## Dependencies

The file depends on Ivytown model-specific PMU encodings, offcore response MSR semantics, PEBS support for selected retired-load events, and perf's ability to express counter masks and model-specific register filters. It is tightly coupled to metric files that reference cache and offcore event names.

## Integration Points

These aliases are used by `perf list`, `perf stat`, sampling workflows, and top-down metrics that separate L1, L2, LLC, local DRAM, remote DRAM, remote HITM, snoop, and request-buffer effects. They integrate with memory and frontend/pipeline events to explain whether backend stalls are caused by cache hierarchy behavior or offcore latency.

## Risks

Offcore response events are especially sensitive because `MSRValue` encodes detailed filter combinations; a wrong value changes local/remote, hit/miss, or snoop meaning. Some events count cycles or occupancy rather than requests. PEBS and counter constraints vary by event. Several event names are similar but distinguish demand loads, RFOs, prefetches, and all requests, so formulas must reference the intended traffic class.

## Test/Build Signals

Signals include successful JSON validation, generated offcore aliases retaining MSR fields, `perf list` visibility for cache and `OFFCORE_RESPONSE.*` events, and runtime validation with L1/L2-friendly loops, LLC-miss workloads, remote-memory tests, lock-heavy tests, and store-queue pressure workloads.
