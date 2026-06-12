# Research: sources/linux/tools/perf/pmu-events/arch/x86/haswell/memory.json

## Purpose

`memory.json` defines Haswell client PMU events for memory behavior. It covers Hardware Lock Elision retirement outcomes, memory ordering machine clears, precise load-latency thresholds, misaligned memory references, and a broad set of offcore response events for L3 misses and local DRAM responses.

## Important APIs/Data Structures

The file is a JSON array of event descriptor objects. Important fields include `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, `PublicDescription`, `PEBS`, `Data_LA`, `MSRIndex`, `MSRValue`, and `Errata`. Major event families are `HLE_RETIRED.*`, `MACHINE_CLEARS.MEMORY_ORDERING`, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*`, `MISALIGN_MEM_REF.*`, and `OFFCORE_RESPONSE.*`.

## Control Flow

Perf's PMU event generation reads each object and emits lookup metadata for named Haswell events. At runtime, a user-selected event name maps to the listed event code, unit mask, counter constraints, PEBS/load-address capability, sample period hint, and any required offcore MSR filter. Offcore response entries use `MSRIndex` and `MSRValue` to program response filters in addition to the core event selector.

## Dependencies

The descriptors depend on Haswell core PMU encodings, PEBS support for precise events, offcore response MSR programming, and perf's ability to interpret optional fields such as `Data_LA` and `Errata`. Derived metrics in `hsw-metrics.json` can depend on these event names for memory bandwidth, memory latency, lock contention, and offcore bottleneck categories.

## Integration Points

This file supplies raw memory events to perf's x86 Haswell event table. The load-latency threshold events integrate with sampling workflows, while the offcore events integrate with metric formulas and memory hierarchy analysis that distinguishes request type, L3 miss state, and local DRAM response.

## Risks

Offcore response events are especially sensitive because the event code is not enough; an incorrect `MSRValue` silently selects the wrong request or response class. PEBS and `Data_LA` annotations must match hardware behavior or sampled addresses may be unavailable or misleading. Errata-tagged entries such as HLE abort subevents require users and tooling to account for hardware caveats.

## Test/Build Signals

Signals include valid JSON, successful PMU event table generation, `perf list` showing the Haswell memory event names, and `perf stat` accepting representative `HLE_RETIRED`, `MEM_TRANS_RETIRED`, and `OFFCORE_RESPONSE` events. Hardware tests should verify that PEBS-qualified load-latency events can sample precisely and that offcore events program their required MSR filters.
