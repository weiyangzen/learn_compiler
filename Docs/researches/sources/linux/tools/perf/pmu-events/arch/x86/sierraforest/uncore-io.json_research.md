# Research: sources/linux/tools/perf/pmu-events/arch/x86/sierraforest/uncore-io.json

## Purpose

This JSON file defines Sierra Forest uncore I/O PMU aliases for perf. It contains 168 package-scoped `IIO` events for I/O clockticks, PCIe completion buffer inserts and occupancy, CPU-to-I/O and I/O-to-CPU data or transaction requests, IOMMU lookup/cache activity, outstanding request occupancy, request target classification, and posted-write-tracker occupancy.

## Important APIs/Data Structures

The file is a top-level JSON array of event objects. Every entry has `BriefDescription`, `Counter`, `EventCode`, `EventName`, `PerPkg`, `PortMask`, and `Unit`; most entries also have `UMask`, and many carry `FCMask` and `Experimental`.

All events use `Unit: "IIO"`, `PerPkg: "1"`, and counters `0,1,2,3`. Major event families include `UNC_IIO_DATA_REQ_OF_CPU` with 35 variants, `UNC_IIO_TXN_REQ_OF_CPU` with 32 variants, `UNC_IIO_DATA_REQ_BY_CPU` and `UNC_IIO_TXN_REQ_BY_CPU`, `UNC_IIO_COMP_BUF_INSERTS`, `UNC_IIO_COMP_BUF_OCCUPANCY`, `UNC_IIO_IOMMU0`, `UNC_IIO_IOMMU1`, `UNC_IIO_IOMMU3`, and `UNC_IIO_NUM_REQ_OF_CPU_BY_TGT`.

## Control Flow

There is no executable control flow. Perf's PMU event tooling parses each JSON object and turns `EventName` into an alias for the IIO uncore PMU programming fields. Runtime selection of an alias supplies the event code, unit mask, package scope, counter constraints, port mask, and optional filter-control mask.

The naming convention carries most of the semantic branching: `BY_CPU` versus `OF_CPU` distinguishes traffic direction, `DATA_REQ` versus `TXN_REQ` distinguishes payload class, suffixes such as `MEM_READ`, `MEM_WRITE`, `PEER_READ`, and `PEER_WRITE` select request type, and `PART0` through `PART7` or `ALL_PARTS` select partition scope.

## Dependencies

The table depends on Sierra Forest exposing an `IIO` uncore PMU with four programmable counters and package-level counting. It also depends on perf's pmu-events schema accepting IIO-specific fields such as `PortMask` and `FCMask`, plus common fields such as `EventCode`, `UMask`, `Counter`, `PerPkg`, and `Experimental`.

## Integration Points

These aliases integrate with perf's Sierra Forest event catalog and appear through `perf list` on matching systems. They complement Sierra Forest memory-controller, interconnect, CXL, and cache uncore files by describing the I/O edge of system traffic. IOMMU events connect DMA translation behavior to I/O traffic, while completion-buffer and outstanding-request events can identify IIO backpressure.

## Risks

One hundred two entries are marked `Experimental`, so downstream metrics should treat those names and semantics as less stable. The file has many aliases that differ only by direction, request type, or partition; choosing `BY_CPU` when `OF_CPU` was intended can invert the analysis. `PortMask` and `FCMask` are hardware selector fields, so losing or normalizing them incorrectly would create aliases that parse but count the wrong traffic.

## Test/Build Signals

The file parses as valid JSON and contains 168 entries. Build validation should verify that all entries retain `Unit: "IIO"`, `PerPkg: "1"`, and IIO filter fields. Runtime smoke tests on Sierra Forest should confirm `perf list` exposes representative aliases such as `UNC_IIO_CLOCKTICKS`, `UNC_IIO_COMP_BUF_INSERTS.CMPD.ALL_PARTS`, `UNC_IIO_DATA_REQ_BY_CPU.MEM_READ.ALL_PARTS`, `UNC_IIO_IOMMU0.ALL_LOOKUPS`, and `UNC_IIO_NUM_REQ_OF_CPU_BY_TGT.MEM`.
