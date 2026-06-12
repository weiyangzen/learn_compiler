# Research: sources/linux/tools/perf/pmu-events/arch/x86/sapphirerapids/virtual-memory.json

## Purpose

This file defines Sapphire Rapids virtual-memory and TLB-walk PMU events for Linux `perf`. It contains 20 core events covering data-load, data-store, and instruction TLB misses, second-level TLB hits, active and pending page walks, and completed walks by page size. It provides symbolic event names for diagnosing address-translation overhead.

## Important APIs/data structures

The file is a JSON array of event objects. Important fields include `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, and `PublicDescription`; one or more entries may use `CounterMask` for threshold-like semantics. Events are named around `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, and `ITLB_MISSES.*`.

## Control flow

This is declarative data with no direct control flow. Perf's pmu-events tooling parses the array and emits metadata that maps each event name to the core PMU event code and unit mask. At runtime, users select these names and perf configures the core PMU counters through the kernel perf_event interface.

## Dependencies

The file depends on the Sapphire Rapids core PMU encoding for TLB-related events and on perf's standard JSON schema for x86 events. It is selected through the Sapphire Rapids architecture event map and shares core PMU counter resources with other programmed events. `SampleAfterValue` influences default sampling periods for events used in sampling mode.

## Integration points

Integration points include `perf list`, `perf stat`, and `perf record` workflows that analyze page-walk and translation behavior. These events connect naturally to memory-latency and pipeline-stall metrics because expensive page walks often surface as backend or frontend stalls.

## Risks

The main risk is semantic confusion between active cycles, pending walks, completed walks, and page-size-specific completions. Some derived metrics may accidentally mix counts and cycles. Since these are core PMU events, they compete for limited core counters and can be affected by multiplexing if too many events are requested.

## Test/build signals

A successful perf build should parse the file and include the 20 events in generated tables. On Sapphire Rapids, `perf list` should expose the `DTLB_*` and `ITLB_*` names, and `perf stat` smoke tests should be able to count common events such as `DTLB_LOAD_MISSES.WALK_COMPLETED`. Sampling tests should confirm the default periods are accepted by perf.
