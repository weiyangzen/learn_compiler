# Research: sources/linux/tools/perf/pmu-events/arch/x86/sierraforest/uncore-cache.json

## Purpose

This file defines Sierra Forest uncore cache and CHA/CMS hardware events for Linux `perf`. It supplies raw event metadata for cache/home-agent measurements such as CHA clockticks, directory lookups and updates, distress signals, LLC lookups and victims, request categories, SF evictions, TOR inserts, and TOR occupancy.

The file contains 336 JSON event records. Most records target the `CHA` unit, with a smaller `CHACMS` group for CMS units attached to CHA.

## Important APIs/Data Structures

The data structure is a JSON array of perf PMU event objects. Common fields are:

- `EventName`: perf-visible event identifier, such as `UNC_CHA_CLOCKTICKS`, `UNC_CHA_LLC_LOOKUP.DATA_RD`, `UNC_CHA_TOR_INSERTS.IA_MISS_DRD`, or `UNC_CHA_TOR_OCCUPANCY.*`.
- `EventCode`: raw event select value, represented as a string such as `0x01`, `0x34`, `0x35`, `0x36`, `0x37`, `0x53`, `0x54`, or `0x5b`.
- `UMask`: unit mask selecting sub-events or filters for many CHA events.
- `Counter`: allowed hardware counters, usually `0,1,2,3`.
- `Unit`: PMU block name. This file has 333 `CHA` events and 3 `CHACMS` events.
- `PerPkg`: marks package-scoped uncore counting.
- `PortMask`: present for some events that need port filtering.
- `Experimental`: marks 148 events as experimental.
- `BriefDescription` and optional `PublicDescription`: human-readable descriptions for listing and documentation.

Large event families include `UNC_CHA_TOR_INSERTS` with 128 records, `UNC_CHA_TOR_OCCUPANCY` with 119 records, `UNC_CHA_LLC_LOOKUP` with 27 records, `UNC_CHA_LLC_VICTIMS` with 15 records, `UNC_CHA_REMOTE_SF` with 12 records, and smaller groups for directory, distress, request, OSB, and SF eviction behavior.

## Control Flow

There is no executable control flow. Perf consumes this as declarative raw-event metadata:

1. The Sierra Forest PMU event table loader reads each object.
2. `Unit` selects the uncore PMU instance type, primarily CHA.
3. `EventCode`, `UMask`, `Counter`, and optional `PortMask` are translated into event encoding constraints.
4. `EventName` becomes the user-visible selector and a target for metric expressions.
5. During measurement, perf schedules the event on package-level CHA or CHACMS counters and reports counts or uses them in derived metrics.

Many families encode related variants with the same `EventCode` but different `UMask` values. For example, LLC lookup events use `EventCode` `0x34` with masks for local/remote, code/data, read/write, and miss categories; TOR insert and occupancy families split activity by requester, opcode, locality, and hit/miss behavior.

## Dependencies

The file depends on perf's PMU event JSON schema and the Sierra Forest uncore PMU driver support for `CHA` and `CHACMS` units. It also depends on hardware support for package-scoped uncore counters, counter indexes `0,1,2,3`, and the documented meaning of each event code and mask.

Metric files depend on this file through event names such as `UNC_CHA_TOR_INSERTS.IO_PCIRDCUR`, `UNC_CHA_TOR_INSERTS.IO_MISS_PCIRDCUR`, `UNC_CHA_TOR_INSERTS.IO_ITOM`, `UNC_CHA_TOR_INSERTS.IA_MISS_DRD`, and LLC lookup or victim events. Those names are used to build higher-level cache, memory, NUMA, and I/O bandwidth/miss metrics.

## Integration Points

This is a foundational raw-event table for Sierra Forest uncore cache analysis. It integrates with:

- Derived metrics that compute I/O read/write bandwidth, I/O L3 miss percentages, LLC miss rates, NUMA locality, and memory bandwidth.
- Perf's event listing and parser, where `EventName` strings become selectors accepted by `perf stat` and metric expressions.
- The per-package uncore counting model, where `PerPkg` and `Unit` determine aggregation across CHA instances.
- Other Sierra Forest uncore files that cover memory controllers, I/O, CXL, power, and interconnect traffic, forming a complete platform event catalog.

The file also gives perf enough metadata to distinguish raw cache events from related interconnect or memory-controller events, while still allowing metrics to combine those domains.

## Risks

The main correctness risk is mask specificity. Many entries share an `EventCode` and differ only by `UMask`; a wrong mask can count a different transaction class while still producing valid data. The LLC lookup descriptions call out non-standard filtering behavior and state-selection requirements, so users or derived metrics can get zero or overbroad counts if filters are not encoded exactly.

Counter scheduling is another risk because most events are constrained to four CHA counters. Metrics that combine many CHA events may multiplex, reducing precision. Package aggregation can also hide per-CHA hot spots unless the perf invocation exposes per-instance data.

Experimental events may be less stable. This file marks 148 records as experimental, so downstream metrics or scripts should avoid assuming that every event has final semantics across kernel or perf versions.

## Test/Build Signals

The file is valid JSON with 336 records. The observed schema keys are `BriefDescription`, `Counter`, `EventCode`, `EventName`, `Experimental`, `PerPkg`, `PortMask`, `PublicDescription`, `UMask`, and `Unit`.

Useful validation signals are successful pmu-events table generation, successful `perf list` exposure of representative events such as `UNC_CHA_CLOCKTICKS`, `UNC_CHA_LLC_LOOKUP.DATA_RD`, and `UNC_CHA_TOR_INSERTS.*`, and runtime `perf stat` collection on Sierra Forest hardware. Metrics in `srf-metrics.json` that reference CHA events provide an additional integration check because unresolved event names should fail during metric parsing or use.
