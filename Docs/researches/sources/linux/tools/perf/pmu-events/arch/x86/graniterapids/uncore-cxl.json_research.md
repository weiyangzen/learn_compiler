# Research: sources/linux/tools/perf/pmu-events/arch/x86/graniterapids/uncore-cxl.json

## Purpose
This file defines a small Granite Rapids perf PMU event table for uncore CXL-related units. It exposes one clock event and two buffer/allocation events for CXL bridge, cache/memory, and datapath blocks.

The file contains 3 event records: `UNC_B2CXL_CLOCKTICKS`, `UNC_CXLCM_RxC_PACK_BUF_INSERTS.MEM_DATA`, and `UNC_CXLDP_TxC_AGF_INSERTS.M2S_DATA`. All are package-scoped uncore events.

## Important APIs/data structures
The top-level data structure is a JSON array of perf pmu-events records. Important fields are:

- `EventName`: the perf-visible uncore event alias.
- `Unit`: the uncore PMU block, one of `B2CXL`, `CXLCM`, or `CXLDP`.
- `PerPkg`: set to `1`, so counts are package scoped.
- `EventCode` and `UMask`: hardware selector fields. The clock event uses event code `0x01`; the CXLCM packing-buffer insert uses `0x41` and mask `0x10`; the CXLDP AGF insert uses `0x02` and mask `0x20`.
- `Counter`: counter eligibility. `UNC_B2CXL_CLOCKTICKS` uses counters `0,1,2,3`; `UNC_CXLCM_RxC_PACK_BUF_INSERTS.MEM_DATA` uses `4,5,6,7`; `UNC_CXLDP_TxC_AGF_INSERTS.M2S_DATA` uses `0,1,2,3`.
- `PortMask`: present on the clock event as `0x000`.
- `BriefDescription`: short user-facing explanation.

## Control flow
The file has no executable control flow. Perf consumes it through the standard event-table path:

1. The pmu-events tooling parses the three JSON records.
2. Generated tables register aliases for the B2CXL, CXLCM, and CXLDP uncore PMUs.
3. At runtime, perf resolves the requested event name for a Granite Rapids system.
4. Perf opens the corresponding uncore PMU instance and programs the event code, unit mask, package scope, and allowed counter.
5. Counts are reported as package-level CXL block activity.

The data-level flow moves from a baseline clock signal (`B2CXL`) to receive-side memory-data packing-buffer allocations (`CXLCM`) and transmit-side memory-to-system data AGF allocations (`CXLDP`).

## Dependencies
This file depends on Linux perf's pmu-events schema and on Granite Rapids uncore PMU support recognizing the `B2CXL`, `CXLCM`, and `CXLDP` unit names. It also depends on hardware definitions for the event codes, masks, and counter ranges.

Because the file lacks `PublicDescription` fields, downstream documentation quality depends heavily on `EventName` and `BriefDescription`. Consumers that require richer descriptions must derive context from the naming convention or external PMU documentation.

## Integration points
The primary integration point is the generated Granite Rapids perf event database. These aliases should appear in perf event listings for matching systems and be usable with `perf stat` against package-level CXL PMU instances.

This file complements `uncore-cache.json`: that file includes many CXL-related CHA/TOR transaction classifications, while this file exposes direct CXL-unit clock and buffer allocation signals. Together they let users correlate CHA-observed CXL traffic with CXL block-level activity.

## Risks
The main risk is sparse coverage. Compared with other server CXL event files, this table exposes only three events, so users may assume missing CXL aliases are unavailable for Granite Rapids even if hardware can count more signals elsewhere.

Counter constraints differ across the three records. If scheduling logic ignores `Counter`, the CXLCM event could be attempted on the wrong counter group.

The file has only brief descriptions and no `PublicDescription`; that limits discoverability and can make `MEM_DATA` and `M2S_DATA` semantics ambiguous to users without hardware documentation.

## Test/build signals
Useful validation signals are:

- The file parses as a JSON array with 3 unique event names.
- `Unit` values are exactly `B2CXL`, `CXLCM`, and `CXLDP`.
- All records contain `PerPkg`, `Counter`, `EventCode`, `EventName`, and `BriefDescription`.
- The two non-clock records include `UMask`; the clock record includes `PortMask`.
- Perf pmu-events generation should complete, and `perf list` on Granite Rapids should expose the three CXL uncore aliases.

There are no local unit tests because the source is declarative metadata. The strongest validation is successful table generation plus runtime scheduling on Granite Rapids hardware with visible CXL uncore PMUs.
