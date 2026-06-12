# Research: sources/linux/tools/perf/pmu-events/arch/x86/nehalemep/cache.json

## Purpose

This file defines Nehalem EP cache, load, and offcore-response PMU events for perf. It is a large event table covering L1 data and instruction cache behavior, L2 requests and transactions, cache-line state transitions, memory-load retirement, uncore-retired memory categories, split/store blocking, and many offcore response combinations.

The file contains 324 event records. Most are core PMU aliases without an explicit `Unit`, relying on the architecture/model mapping and `counter.json` for the Nehalem EP core PMU shape.

## Important APIs/Data Structures

The file is a JSON array of perf event objects. Important fields include:

- `EventName`: public aliases such as `L1D.REPL`, `L2_RQSTS.MISS`, `LONGEST_LAT_CACHE.MISS`, `MEM_LOAD_RETIRED.LLC_MISS`, and many `OFFCORE_RESPONSE.*` combinations.
- `EventCode` and `UMask`: base PMU encoding.
- `Counter`: counter eligibility, often `0,1` or `0,1,2,3`.
- `MSRIndex` and `MSRValue`: offcore-response filter programming for events that need an auxiliary MSR.
- `PEBS`: marks events that support precise event-based sampling.
- `SampleAfterValue`: default sample period.
- `BriefDescription`: perf-facing description.

The dominant data pattern is combinatorial `OFFCORE_RESPONSE` aliases. They combine request classes such as demand data, demand RFO, prefetch, ifetch, core writeback, or any request with response locations such as local cache, remote cache, local/remote DRAM, HITM, or MMIO.

## Control Flow

There is no executable control flow. Perf's event-generation tooling parses the objects and emits Nehalem EP event-table entries. At runtime, simple cache events program `EventCode` and `UMask`; offcore response events also program the specified MSR filter. PEBS-capable entries can be selected for precise sampling where supported by the kernel and hardware.

## Dependencies

The file depends on the Nehalem EP CPU mapping in perf, the pmu-events JSON parser, the core counter model declared for this architecture, and kernel support for offcore response MSR programming. PEBS-marked events depend on hardware and kernel support for precise sampling.

## Integration Points

Integration points include `perf list` cache aliases, `perf stat` for cache and offcore counts, `perf record` for PEBS-capable load events, and higher-level cache/memory metrics. The file overlaps conceptually with `memory.json`, but this file includes both cache hierarchy events and broad offcore response categories beyond DRAM-only filters.

## Risks

The largest risk is offcore MSR filter correctness. The many similar `OFFCORE_RESPONSE.*` aliases differ mainly by `MSRValue`, so generated tooling must preserve the auxiliary fields exactly. Users may also confuse cache references, misses, state-specific accesses, and offcore response locations because the names are dense. PEBS availability must not be assumed for all events. Counter constraints matter on older hardware with only four generic counters.

## Test/Build Signals

Validation should include JSON parsing, generated-table creation, and checks that `MSRIndex`/`MSRValue` survive for offcore events. Runtime smoke tests can use `perf list` to confirm L1, L2, LLC, and offcore aliases appear for Nehalem EP. Representative `perf stat` tests should cover a simple cache event and an offcore-response event, while PEBS smoke testing should use a `PEBS`-marked retired memory-load event if hardware is available.
