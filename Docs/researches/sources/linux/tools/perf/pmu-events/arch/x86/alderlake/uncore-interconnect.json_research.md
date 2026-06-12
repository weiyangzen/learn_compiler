# Research: sources/linux/tools/perf/pmu-events/arch/x86/alderlake/uncore-interconnect.json

## Purpose

`uncore-interconnect.json` defines Alder Lake uncore interconnect and arbitration PMU events. It exposes coherency tracker requests, data occupancy, data requests, IFA occupancy aliases, request-tracker occupancy, and request-tracker request counts.

The file contains 11 records, all package-scoped through `PerPkg: 1` and all using the `ARB` PMU unit. It includes experimental and deprecated records, making it both a measurement source and a compatibility map for older names.

## Important APIs and Data Structures

The file is a JSON array of uncore event dictionaries. Important fields are:

- `EventName`: public alias, for example `UNC_ARB_COH_TRK_REQUESTS.ALL` and `UNC_ARB_TRK_OCCUPANCY.RD`.
- `BriefDescription`: explanation of the arbitration or tracker count.
- `EventCode` and `UMask`: uncore event encoding.
- `Counter`: allowed ARB counters, usually `0` or `0,1`.
- `Unit`: always `ARB`.
- `PerPkg`: always `1`, indicating package-level collection.
- `Experimental`: present on six records.
- `Deprecated`: present on two records.

The event families are `UNC_ARB_COH_TRK_REQUESTS`, `UNC_ARB_DAT_OCCUPANCY`, `UNC_ARB_DAT_REQUESTS`, `UNC_ARB_IFA_OCCUPANCY`, `UNC_ARB_REQ_TRK_OCCUPANCY`, `UNC_ARB_REQ_TRK_REQUEST`, `UNC_ARB_TRK_OCCUPANCY`, and `UNC_ARB_TRK_REQUESTS`.

## Control Flow

This file is declarative. Perf's flow is:

1. Parse the JSON into generated uncore PMU event aliases.
2. Match aliases to the package-scoped `ARB` unit.
3. Program the uncore event code, umask, and allowed counter.
4. Report package-level counts or provide them to uncore/interconnect metrics.

Deprecated aliases such as `UNC_ARB_DAT_REQUESTS.RD` and `UNC_ARB_IFA_OCCUPANCY.ALL` remain available while pointing users toward newer events.

## Dependencies

The file depends on perf's uncore PMU support for Alder Lake ARB units and package-scoped event handling. It also depends on perf preserving `Experimental`, `Deprecated`, and `PerPkg` metadata through table generation.

Uncore or SoC metrics can use these records to estimate interconnect pressure, coherent read activity, and request tracker occupancy.

## Integration Points

The records integrate with `perf list` for uncore PMU discovery and with `perf stat` package-level collection. The `PerPkg` field tells perf and users that counts are not per logical CPU. The `Experimental` marker communicates lower confidence or less-stable semantics.

Aliases such as `UNC_ARB_REQ_TRK_OCCUPANCY.DRD` and `UNC_ARB_TRK_OCCUPANCY.RD` integrate with newer naming while older `DAT` or `IFA` aliases remain for compatibility.

## Risks

Package-scoped uncore events can be misinterpreted as per-core counts if `PerPkg` is ignored. That would skew rates and per-thread attribution.

Experimental events may change semantics or availability. Metrics that rely on them should be reviewed carefully.

Deprecated aliases should not be preferred in new metrics, but removing them can break existing scripts. The alias relationships in descriptions need to stay accurate.

## Test and Build Signals

Useful checks include:

- `jq empty sources/linux/tools/perf/pmu-events/arch/x86/alderlake/uncore-interconnect.json` succeeds.
- The file contains 11 records and 11 unique event names.
- All records have `Unit: ARB` and `PerPkg: 1`.
- Six records are marked experimental and two are marked deprecated.
- Representative aliases include `UNC_ARB_COH_TRK_REQUESTS.ALL`, `UNC_ARB_DAT_OCCUPANCY.ALL`, `UNC_ARB_REQ_TRK_REQUEST.DRD`, and `UNC_ARB_TRK_REQUESTS.RD`.
- Perf generation should preserve uncore unit and package-scope metadata.
