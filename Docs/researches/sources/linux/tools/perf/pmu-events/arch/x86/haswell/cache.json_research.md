# Research: sources/linux/tools/perf/pmu-events/arch/x86/haswell/cache.json

## Purpose

This file defines Haswell cache, memory-request, and offcore-response PMU events for Linux perf. It is a JSON array of 94 descriptors covering L1D replacement and pending misses, L2 request and line movement, lock cycles, longest-latency cache references, memory uops retired, offcore requests, outstanding requests, and offcore responses.

The purpose is to make Haswell cache hierarchy behavior accessible through perf aliases instead of raw event selectors and MSR programming details.

## Important APIs/Data Structures

Each descriptor is a PMU event object. Important fields include:

- `EventName`: user-facing alias such as `L1D.REPLACEMENT`, `L2_RQSTS.MISS`, `MEM_LOAD_UOPS_RETIRED.L3_MISS`, or `OFFCORE_RESPONSE.*`.
- `EventCode` and `UMask`: core PMU selector values.
- `Counter`: mostly `0,1,2,3`, with some events constrained to counter `2`.
- `CounterMask`, `AnyThread`, `PEBS`, and `Data_LA`: modifiers for cycle thresholding, cross-thread counting, precise events, and data linear-address sampling.
- `MSRIndex` and `MSRValue`: used by offcore-response style events that require extra model-specific register filters.
- `Errata`: present on 35 entries, especially several L2 and frontend-adjacent memory request events.
- `SampleAfterValue`, `BriefDescription`, and `PublicDescription`: sampling and user-facing metadata.

Major families include `L1D_PEND_MISS`, `L2_LINES_IN`, `L2_LINES_OUT`, `L2_RQSTS`, `L2_TRANS`, `MEM_LOAD_UOPS_RETIRED`, `MEM_UOPS_RETIRED`, `OFFCORE_REQUESTS`, `OFFCORE_REQUESTS_OUTSTANDING`, and `OFFCORE_RESPONSE`.

## Control Flow

The file is declarative. Perf's pmu-events generation step parses the descriptors and builds lookup tables. At runtime, an alias resolves to event code, unit mask, optional counter mask, optional PEBS/data-address capability, optional MSR filter programming, and counter constraints.

Offcore response entries are the most control-sensitive data: they require programming `MSRIndex`/`MSRValue` filters in addition to the event selector, so their effective behavior is split between the event entry and the offcore MSR configuration.

## Dependencies

This file depends on Haswell core PMU semantics and perf support for advanced fields such as `MSRIndex`, `MSRValue`, `PEBS`, `Data_LA`, `AnyThread`, and errata annotations. Hardware dependency is especially important for offcore events, because MSR filter values are model-specific.

The descriptors also depend on perf's event scheduler respecting counter restrictions such as counter-2-only events in the L1D pending miss family.

## Integration Points

The file integrates with the Haswell x86 perf event table and user-facing `perf list`, `perf stat`, and `perf record` workflows. PEBS and `Data_LA` entries connect to precise memory profiling. Offcore response aliases connect to MSR-based request source, snoop, local/remote, and cache-level filtering.

The event families are common inputs to cache-miss rate, L2 hit/miss, memory bandwidth pressure, and latency analysis scripts.

## Risks

The 35 errata-tagged entries are a major risk area; users and automated analyses should preserve the `Errata` field and avoid treating those events as universally reliable. Some event codes appear in different casing or spacing forms, so normalization scripts should avoid accidentally changing selector strings.

Offcore events can silently mislead if `MSRIndex` or `MSRValue` is dropped by tooling. Counter constraints and PEBS requirements may also cause scheduling failures or unexpected multiplexing.

## Test/Build Signals

The file is valid JSON and contains 94 descriptors. Build signals are successful pmu-events conversion and compilation of generated Haswell tables. Runtime signals include `perf list` showing cache and offcore aliases, `perf stat` accepting representative L1D/L2/MEM/OFFCORE events, and PEBS-capable sampling working for precise memory events on Haswell hardware.
