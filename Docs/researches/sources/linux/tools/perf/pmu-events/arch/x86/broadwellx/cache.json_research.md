# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwellx/cache.json

## Purpose

This file defines BroadwellX cache-related raw PMU events for Linux perf. It is an array of 88 event records covering L1 data cache behavior, L2 requests and line states, last-level cache and offcore response behavior, TLB-related cache interactions, snoop/HITM-style events, and related load miss sampling support. These records are hardware event metadata used by perf to expose named events and to support derived metrics in `bdx-metrics.json`.

## Important APIs/data structures

Each object is a perf pmu-events raw event descriptor. Common fields are:

- `EventName`: user-facing perf event name, for example `L1D.REPLACEMENT`, `L1D_PEND_MISS.PENDING`, `L2_LINES_IN.ALL`, or `MEM_LOAD_UOPS_RETIRED.*`.
- `EventCode` and `UMask`: raw hardware encoding components.
- `Counter`: allowed programmable counters, commonly `0,1,2,3`, with some events restricted to specific counters.
- `CounterMask`: optional cmask qualifier used for cycle-threshold style events.
- `AnyThread`: optional flag for any-thread counting on a physical core.
- `PEBS` and `Data_LA`: sampling capability markers; this file contains several load-related records with PEBS/data linear-address support.
- `MSRIndex` and `MSRValue`: model-specific register filter programming, used by offcore-response style events.
- `Errata`: model-specific correctness caveats attached to selected events.
- `SampleAfterValue`: default sampling period.
- `BriefDescription` and `PublicDescription`: concise and detailed event documentation.

## Control flow

The file is declarative. perf parses the array into named event descriptors. When a user selects an event by `EventName`, perf encodes the event using `EventCode`, `UMask`, counter mask, any-thread flag, MSR filters, and allowed counter constraints. During sampling, PEBS and data-address flags determine whether precise event-based sampling or memory address attribution may be requested.

Derived control flow appears when metrics in `bdx-metrics.json` reference cache events. For example, event counts can become cache hit/miss ratios, L1/L2/L3 bound estimates, load miss latency proxies, or bandwidth-related calculations.

## Dependencies

The records depend on BroadwellX PMU semantics and perf's x86 event parser. Events with `MSRIndex` and `MSRValue` depend on perf support for programming the appropriate model-specific offcore response registers. `PEBS` and `Data_LA` depend on precise sampling support in the kernel and processor. The data is also consumed by metric expressions in `bdx-metrics.json`, where names such as `L1D.REPLACEMENT`, `L1D_PEND_MISS.FB_FULL`, `L2_LINES_IN.ALL`, and `MEM_LOAD_UOPS_RETIRED.*` are referenced directly.

## Integration points

The file integrates with the BroadwellX event-map generation flow under `tools/perf/pmu-events`. It feeds generated perf event tables for `perf list` and `perf stat`, and it supplies raw events for top-down, memory, and cache metric groups. Offcore-response and MSR-backed records are especially tied to x86 perf PMU programming paths, because a raw event record may require both the event select register and an associated MSR filter.

## Risks

The highest risk is incorrect raw encoding or filter metadata. JSON validity alone does not prove that an `EventCode`, `UMask`, `MSRIndex`, or `MSRValue` selects the intended BroadwellX event. Counter restrictions and `CounterMask` values can make events unschedulable if they are wrong. PEBS/Data_LA flags must match hardware capability; otherwise users may request precise or address sampling that fails or produces misleading output.

Errata-tagged events require careful interpretation because counts may be inaccurate under documented conditions. Another practical risk is that cache event names are referenced by metrics; renaming or removing an event can break higher-level metric evaluation.

## Test/build signals

Validation starts with parsing the file as JSON and checking all 88 records have `EventName`, `EventCode`, `UMask`, `Counter`, and `SampleAfterValue`. Build-time pmu-events generation should complete without duplicate-name or schema warnings. Integration checks should resolve all cache event names referenced from `bdx-metrics.json`. Runtime checks on BroadwellX hardware can use `perf list` for event visibility and `perf stat -e` on representative L1D, L2, MEM_LOAD_UOPS, and offcore events to verify scheduling and permissions.
