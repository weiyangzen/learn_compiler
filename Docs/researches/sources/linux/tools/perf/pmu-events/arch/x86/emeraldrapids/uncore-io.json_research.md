# Research: sources/linux/tools/perf/pmu-events/arch/x86/emeraldrapids/uncore-io.json

## Purpose

This file is a Linux `perf` PMU event description table for Emerald Rapids x86 uncore I/O monitoring. It declares named aliases for Integrated I/O (`IIO`), M2PCIe (`M2PCIe`), and IIO free-running counters so users and tooling can request meaningful event names instead of raw event selector encodings.

The table covers I/O clock ticks, inbound and outbound PCIe traffic, completion buffer activity, IOMMU activity, CPU-originated and CPU-targeted request classes, peer-to-peer credit flow, RxC/TxC credit and occupancy signals, and free-running IIO bandwidth counters. The data is architecture-specific and is intended to be consumed by perf's PMU event table generator and runtime event lookup logic.

## Important APIs and Data Structures

The file is a JSON array of 375 event objects. Each object is a declarative event record rather than executable code. The important fields are:

- `EventName`: public perf alias, such as `UNC_IIO_CLOCKTICKS`, `UNC_IIO_COMP_BUF_INSERTS.CMPD.PART0`, or `UNC_M2P_RxC_INSERTS.IIO_NCB`.
- `Unit`: target uncore PMU unit. This file contains 214 `IIO` records, 152 `M2PCIe` records, and 9 `iio_free_running` records.
- `EventCode`: raw event selector value, including regular event codes such as `0xc2`, `0xd5`, `0x40`, `0x83`, and free-running pseudo-code `0xff`.
- `UMask`: unit mask selecting sub-events such as PCIe part, traffic class, credit type, or channel.
- `Counter`: allowed hardware counter indexes, often `0,1,2,3` for programmable IIO events, `2,3` for some occupancy events, fixed counter indexes for free-running bandwidth parts, or M2PCIe-specific counter sets.
- `PortMask`: lane/part/port selector for IIO events. Common patterns include `0xff` for all parts and one-hot masks for `PART0` through `PART7`.
- `FCMask`: flow-control mask used by many request, completion, and credit events.
- `PerPkg`: marks package-scoped uncore events.
- `Experimental`: marks records whose event semantics or support are less stable.
- `BriefDescription` and `PublicDescription`: user-facing descriptions shown by perf tooling and documentation generation.

The naming convention is itself structural. `UNC_IIO_*` events describe IIO block counters, `UNC_M2P_*` events describe M2PCIe path and credit behavior, suffixes like `.ALL_PARTS`, `.PART0`, `.IOMMU0`, `.NCB`, `.NCS`, and `.DRS` encode filter dimensions, and `_FREERUN` marks counters from the `iio_free_running` unit.

## Control Flow

There is no runtime control flow in this JSON file. The effective control flow is data-driven:

1. Perf's PMU event build tooling reads architecture event JSON files under `tools/perf/pmu-events/arch/x86`.
2. The generator validates and compiles each record into perf's internal event tables for the Emerald Rapids model.
3. At runtime, perf resolves a user-provided alias such as `unc_iio_clockticks` or `UNC_M2P_IIO_CREDITS_USED.NCB_0` against those generated tables.
4. The selected record contributes raw PMU encoding fields: `EventCode`, `UMask`, optional `PortMask`, optional `FCMask`, target `Unit`, package scope, and legal counter constraints.
5. The kernel/perf uncore PMU path programs the corresponding IIO, M2PCIe, or free-running counter if the running CPU model exposes that PMU.

The event families use repeated table-driven variants rather than branches. For example, many IIO request and completion events provide one aggregate `ALL_PARTS` alias plus per-part aliases for `PART0` through `PART7`; many M2PCIe credit events split the same hardware event code by `UMask` into `DRS`, `NCB`, and `NCS` variants.

## Dependencies

This file depends on perf's PMU event JSON schema conventions and on the Emerald Rapids uncore PMU hardware definitions. It assumes consumers understand the standard perf event fields used across `tools/perf/pmu-events`, including `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, and descriptive fields.

Functional dependencies include:

- Perf's JSON parser and PMU event table generator.
- The x86 Emerald Rapids model mapping that selects this architecture directory.
- Kernel support for Emerald Rapids uncore PMUs and the unit names used here.
- Hardware semantics for IIO port masks, flow-control masks, free-running counters, and M2PCIe credit channels.

The file does not import or reference other files directly, but it must remain consistent with sibling Emerald Rapids PMU event files and with perf's accepted event-field vocabulary.

## Integration Points

The primary integration point is Linux `perf list` and `perf stat`/recording workflows on Emerald Rapids systems. Successful integration lets users discover these aliases and collect counters without manually writing raw encodings.

The `Unit` field routes records to different PMU instances: programmable `IIO` counters, `M2PCIe` counters, and `iio_free_running` counters. The `PerPkg` marker affects aggregation expectations because these uncore counters are package-scoped, not per logical CPU. `Counter` constrains scheduling because not every event can be placed on every counter. `PortMask` and `FCMask` integrate with PMU-specific config fields that refine what the hardware counts.

Higher-level tooling can group the aliases into I/O bandwidth, PCIe completion, request direction, IOMMU, peer-to-peer, and credit-pressure views. The repeated `.PART*` aliases are integration-friendly because users can either inspect all lanes/parts through aggregate events or isolate a physical partition through a one-hot mask.

## Risks

The main risk is silent mismeasurement. A wrong `EventCode`, `UMask`, `PortMask`, `FCMask`, or `Counter` constraint can still produce a syntactically valid perf event while counting the wrong hardware condition or failing only on specific counter placements.

Several records are marked `Experimental`; 288 of the 375 records carry this marker. Consumers should treat those aliases as less stable across kernel versions, firmware, or future hardware documentation updates.

The event table contains many mechanically similar records, so copy/paste drift is plausible. Descriptions for some part-specific events repeat lane text while only the `EventName` and `PortMask` distinguish the actual part. This is useful for consistency but increases the chance that a description can be misleading even when the selector fields are correct.

Free-running counters have special constraints: `UNC_IIO_BANDWIDTH_IN.PART*_FREERUN` uses fixed counter indexes 1 through 8 and `UNC_IIO_CLOCKTICKS_FREERUN` uses counter 0. Treating these like regular programmable events would be incorrect.

Port and part masks are topology-sensitive. Aliases such as `PART0` through `PART7` assume the Emerald Rapids IIO partitioning model described by the hardware; platform slot wiring can affect how users interpret those counters.

## Test and Build Signals

Basic structural signal: the file parses as JSON and contains 375 event records. The observed field vocabulary is `BriefDescription`, `Counter`, `EventCode`, `EventName`, `Experimental`, `FCMask`, `PerPkg`, `PortMask`, `PublicDescription`, `UMask`, and `Unit`.

Coverage signal: the unit split is 214 `IIO`, 152 `M2PCIe`, and 9 `iio_free_running` records. There are 208 records with `PortMask`, 185 with `FCMask`, and 193 with `PublicDescription`.

Perf build signal: a kernel/perf build that regenerates PMU tables should accept this JSON without schema errors. Useful commands in a full Linux tree would include building `tools/perf` and checking that generated PMU tables include the Emerald Rapids uncore aliases.

Runtime signal on supported hardware: `perf list` should show the `UNC_IIO_*`, `UNC_M2P_*`, and free-running IIO aliases; `perf stat -e` should accept representative events such as `UNC_IIO_CLOCKTICKS`, an IIO `.PART*` event, an M2PCIe credit event, and an `iio_free_running` event. On unsupported hardware, absence of runtime PMUs is expected and should not be interpreted as a JSON parse failure.
