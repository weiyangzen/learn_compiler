# Research: sources/linux/tools/perf/pmu-events/arch/x86/grandridge/uncore-io.json

## Purpose

This JSON file supplies Grand Ridge uncore I/O PMU event aliases for perf. It defines 121 package-scoped events for the `IIO` unit, covering I/O clockticks, completion-buffer inserts and occupancy, CPU-to-I/O and I/O-to-CPU data or transaction request classes, IOMMU events, target breakdowns, and posted-write-tracker occupancy.

## Important APIs/Data Structures

The file is a top-level JSON array of event objects. Common fields are `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, `Unit`, `PerPkg`, `Experimental`, `PortMask`, and `FCMask`. All entries use `Unit: "IIO"` and `PerPkg: "1"`, with counter placement on counters `0,1,2,3`.

The largest families are `UNC_IIO_DATA_REQ_OF_CPU` with 24 variants, `UNC_IIO_TXN_REQ_OF_CPU` with 24 variants, `UNC_IIO_DATA_REQ_BY_CPU` with 18 variants, and `UNC_IIO_TXN_REQ_BY_CPU` with 16 variants. Completion-buffer families each have all-parts and per-part variants. IOMMU families include `UNC_IIO_IOMMU0` and `UNC_IIO_IOMMU1`, and target-oriented counting appears under `UNC_IIO_NUM_REQ_OF_CPU_BY_TGT`.

## Control Flow

The file is declarative. Perf loads the JSON event objects and maps aliases to IIO PMU programming fields. Suffixes encode dimensions such as direction (`BY_CPU` versus `OF_CPU`), payload class (`DATA_REQ` versus `TXN_REQ`), memory or MMIO type, PCIe non-posted read/write categories, completion-buffer partition, IOMMU channel, or request target.

Some entries include `FCMask` or `PortMask`, adding filter-control data beyond the standard event code and unit mask. These filters are part of the runtime PMU programming path when the alias is selected.

## Dependencies

The table depends on Grand Ridge exposing an `IIO` uncore PMU and perf supporting IIO-specific filter fields such as `FCMask` and `PortMask`. It also depends on the common perf PMU event-table schema for event aliases, descriptions, counters, masks, and experimental markers.

## Integration Points

The event aliases integrate with perf's Grand Ridge event catalog and provide the I/O side of system traffic analysis. They can be correlated with cache/home-agent events for CPU-originated memory pressure, with memory-controller events for downstream traffic, and with interconnect events for fabric-level movement. The per-part completion-buffer aliases provide a more granular view when a workload is limited by IIO buffering rather than by core execution.

## Risks

Sixty-one entries are marked `Experimental`, so consumers should treat their exact semantics as less stable. The file has many aliases whose names differ only by direction, request class, target, or completion-buffer partition; misselecting `BY_CPU` versus `OF_CPU` can invert the interpretation. Filter fields such as `FCMask` and `PortMask` are easy to mishandle in generation or tooling if treated as ordinary descriptive metadata rather than hardware selector fields.

## Test/Build Signals

The file parses as valid JSON. Build validation should check support for all fields used by the file, especially `FCMask` and `PortMask`. Runtime signals include `perf list` exposing `UNC_IIO_*` aliases on Grand Ridge and short counting runs successfully programming representative aliases from clockticks, completion-buffer, request-direction, and IOMMU families.
