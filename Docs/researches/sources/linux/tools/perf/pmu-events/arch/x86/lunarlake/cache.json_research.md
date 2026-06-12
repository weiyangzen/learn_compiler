# Research: sources/linux/tools/perf/pmu-events/arch/x86/lunarlake/cache.json

## Purpose

This JSON file defines Intel Lunar Lake cache, memory-access, and offcore-request PMU events for perf's x86 event database. It covers cache-line fills and evictions, L1D and L2 pressure, L3/LLC hit and miss behavior, retired memory instructions and uops, load latency, software prefetches, memory-bound stalls, and offcore request filters.

The file contains 166 event descriptors split across hybrid CPU units: 88 descriptors for `cpu_core` and 78 descriptors for `cpu_atom`.

## Important APIs/Data Structures

The file is a top-level JSON array of event descriptor objects. Important fields are `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `SampleAfterValue`, `BriefDescription`, and optional `PublicDescription`. Several descriptors also use `CounterMask`, `Data_LA`, `MSRIndex`, `MSRValue`, and `Deprecated`.

Major event families include:

- L1 and L2 events: `L1D`, `DL1`, `L1D_MISS`, `L1D_PENDING`, `L2_LINES_IN`, `L2_LINES_OUT`, `L2_REQUEST`, `L2_RQSTS`, `L2_REJECT_XQ`, and `L2_PREFETCHES_THROTTLED`.
- LLC and offcore events: `LONGEST_LAT_CACHE`, `OFFCORE_REQUESTS`, `OFFCORE_REQUESTS_OUTSTANDING`, `OCR`, and `LLC_PREFETCHES_THROTTLED`.
- Retired memory events: `MEM_INST_RETIRED`, `MEM_UOPS_RETIRED`, `MEM_LOAD_RETIRED`, `MEM_LOAD_L3_HIT_RETIRED`, `MEM_LOAD_L3_MISS_RETIRED`, `MEM_LOAD_UOPS_RETIRED`, `MEM_LOAD_UOPS_L3_MISS_RETIRED`, `MEM_LOAD_UOPS_LLC_MISS_RETIRED`, and `MEM_STORE_RETIRED`.
- Stall and scheduler events: `MEM_BOUND_STALLS_IFETCH`, `MEM_BOUND_STALLS_LOAD`, `MEM_SCHEDULER_BLOCK`, `LOCK_CYCLES`, `SQ_MISC`, and `TOPDOWN_FE_BOUND`.
- Prefetch events: `SW_PREFETCH_ACCESS` and hardware prefetch throttle families.

Hybrid duplication is intentional. Some event names appear once for `cpu_core` and once for `cpu_atom`, with different event encodings or descriptions, such as `L2_LINES_OUT.NON_SILENT`, `L2_REQUEST.ALL`, `LONGEST_LAT_CACHE.MISS`, `OCR.DEMAND_DATA_RD.ANY_RESPONSE`, and `OCR.DEMAND_RFO.ANY_RESPONSE`.

## Control Flow

There is no executable control flow in the JSON. Perf consumes it as a data table:

1. The Lunar Lake event map is selected for the host CPU.
2. A user or metric requests a named cache or memory event.
3. Perf resolves the name in the context of the target PMU unit, either `cpu_core` or `cpu_atom`.
4. The selected descriptor supplies event code, mask, counter constraints, sampling period, optional counter mask, and optional MSR filter data.
5. The kernel programs the compatible PMU counter and any required offcore-response MSR filter.

For `OCR.*` and some load-latency events, `MSRIndex` and `MSRValue` add a second programming step beyond the normal event select and unit mask fields.

## Dependencies

The file depends on perf's pmu-events schema, Lunar Lake hybrid PMU support, and kernel support for distinct `cpu_core` and `cpu_atom` PMUs. It also depends on the kernel and perf knowing how to program offcore-response MSRs such as `0x1a6,0x1a7` and latency filter MSR `0x3F6` when `MSRIndex` and `MSRValue` are present.

PEBS-like sampling integration is implied by `Data_LA: 1` on many retired memory and load-latency events. Metrics and user scripts may depend on exact event names for cache hit/miss ratios, memory-bound analysis, and topdown breakdowns.

## Integration Points

The descriptors integrate with `perf list`, `perf stat`, `perf record`, generated pmu-events lookup tables, and Lunar Lake metric expressions. The `Unit` field is critical on this hybrid platform because identical or similar event names may resolve differently for P-core (`cpu_core`) and E-core (`cpu_atom`) PMUs.

Offcore and OCR events integrate with MSR filter programming through `MSRIndex` and `MSRValue`. Retired memory events with `Data_LA` integrate with precise memory sampling workflows that want data addresses. `CounterMask` events such as `L1D_PENDING.LOAD_CYCLES` and `OFFCORE_REQUESTS_OUTSTANDING.CYCLES_WITH_*` turn occupancy-style event streams into cycle counts.

## Risks

Hybrid naming is the main integration risk. Duplicate event names across `cpu_core` and `cpu_atom` are legitimate, but tools and metrics must select the right PMU unit or they may use the wrong event code, mask, or semantic definition.

Offcore events are sensitive to MSR programming. Incorrect `MSRIndex` or `MSRValue` would produce syntactically valid JSON but count the wrong request or response class. Load-latency threshold events similarly depend on the correct `0x3F6` values.

Some events are aggregates over component masks, such as all-loads, all-stores, all responses, or combined L1/L0 replacement events. Users can double count if they sum aggregate and component events together. Counter constraints are also uneven: some precise retired memory events are limited to counters `0,1,2,3`, while load-latency events can be limited to `0,1`.

## Test/Build Signals

Useful validation signals include clean JSON parsing, successful perf pmu-events generation, and `perf list` showing all 166 Lunar Lake cache and memory events under the expected `cpu_core` and `cpu_atom` units. Encoding tests should verify duplicate names resolve per unit rather than being collapsed.

Representative runtime checks should include plain cache events, retired memory events with `Data_LA`, offcore/OCR events with MSR filters, and `CounterMask` cycle events. Metric validation should confirm that Lunar Lake cache and memory metrics resolve all referenced names for both hybrid PMU units.
