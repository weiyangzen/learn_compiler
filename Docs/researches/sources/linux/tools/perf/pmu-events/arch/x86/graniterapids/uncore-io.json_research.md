# Research: sources/linux/tools/perf/pmu-events/arch/x86/graniterapids/uncore-io.json

## Purpose

This file defines Granite Rapids IIO uncore PMU events for Linux perf. It is a JSON array of 168 descriptors focused on PCIe/IIO request, completion, IOMMU, outstanding-request, and transaction counters.

The purpose is to let perf users inspect I/O traffic through named uncore events instead of raw event code, mask, port mask, and flow-control mask combinations.

## Important APIs/Data Structures

Each descriptor is a perf event object. Important fields are:

- `EventName`: `UNC_IIO_*` alias, commonly with `.ALL_PARTS` or `.PART0` through `.PART7` suffixes.
- `EventCode` and `UMask`: hardware event selector values.
- `PortMask`: IIO port partition selector, often `0x0FF` for all parts or one bit for a specific part.
- `FCMask`: flow-control filter used by several PCIe request/completion events.
- `Counter`: allowed counters, including `0,1,2,3`, `2,3`, and some `0,1` entries.
- `Unit`: always `IIO`.
- `PerPkg`, `Experimental`, and `Deprecated`: package scope, maturity, and compatibility metadata.

Major families include `UNC_IIO_COMP_BUF_INSERTS`, `UNC_IIO_COMP_BUF_OCCUPANCY`, `UNC_IIO_DATA_REQ_BY_CPU`, `UNC_IIO_DATA_REQ_OF_CPU`, `UNC_IIO_TXN_REQ_BY_CPU`, `UNC_IIO_TXN_REQ_OF_CPU`, `UNC_IIO_IOMMU*`, and outstanding request counters.

## Control Flow

The file has no executable branches. Its effective flow is table driven: perf loads or generates the event map, matches an event alias, applies the fixed `IIO` unit and any mask fields, and programs a compatible uncore IIO counter.

The repeated `.ALL_PARTS` and `.PARTn` entries form the main selection pattern. The same logical event is exposed once for aggregate port coverage and once per partition by changing `PortMask` and, for occupancy events, sometimes `UMask`.

## Dependencies

This file depends on perf's x86 pmu-events schema supporting IIO-specific filter fields such as `PortMask` and `FCMask`. It also depends on Granite Rapids IIO uncore PMUs exposing compatible counters and accepting the encoded event, unit mask, port mask, and flow-control mask combinations.

The `Deprecated` field appears in the key set, so build tooling must preserve or tolerate deprecated aliases without treating them as active recommendations.

## Integration Points

The descriptors integrate with Linux perf's generated PMU event tables under the Granite Rapids x86 model. The `Unit: IIO` field connects the aliases to kernel uncore IIO PMU devices. `PortMask` and `FCMask` are integration-sensitive because they are not generic core PMU fields; they must be understood by the perf uncore encoding path for the events to work.

User-facing integration is through `perf list` and `perf stat`, where the aliases allow PCIe and IOMMU traffic analysis by partition or aggregate IIO scope.

## Risks

There is heavy duplication across `ALL_PARTS` and individual partition aliases. A wrong `PortMask` or `UMask` on one partition would be hard to spot from descriptions alone. A large subset of entries is `Experimental`, indicating possible documentation or validation gaps.

Counter constraints differ across families, especially occupancy events restricted to counters `2,3`; scheduling incompatible groups may fail or multiplex unexpectedly.

## Test/Build Signals

The file is valid JSON and contains 168 descriptors for the `IIO` unit. Build validation should include perf pmu-events JSON conversion and generated table compilation. Runtime signals on Granite Rapids IIO hardware include `perf list` displaying `UNC_IIO_*` aliases and representative `perf stat` runs accepting aggregate and `PARTn` forms without event encoding errors.
