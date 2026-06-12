# Research: sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-io.json

## Purpose

`uncore-io.json` defines the Cascade Lake X perf PMU event aliases for the IIO uncore block. The file is a data table, not executable code: it gives perf the event names, hardware selector values, masks, counter constraints, package scope, descriptions, and two derived PCIe bandwidth metrics needed to expose IIO traffic, transaction, payload, completion-buffer, link, mask-match, and VTD events.

The table contains 394 event objects. Every object is scoped to `Unit: IIO` and `PerPkg: 1`, so the events describe package-level uncore I/O behavior rather than per-core pipeline activity.

## Important APIs/Data Structures

The top-level structure is a JSON array of perf PMU event objects. The fields used by this file are:

- `EventName`: the alias exposed to perf users, such as `UNC_IIO_CLOCKTICKS`, `UNC_IIO_DATA_REQ_BY_CPU.MEM_READ.PART0`, or `UNC_IIO_VTD_ACCESS.TLB_MISS`.
- `EventCode`: the hardware event select value. Most entries use values such as `0x83`, `0x84`, `0xC0`, `0xC1`, `0xC2`, `0xD5`, `0x40`, or `0x41`; `UNC_IIO_NOTHING` has no event code.
- `UMask`: the subevent selector that distinguishes request type, direction, part, VTD target, mask-match flavor, or completion-buffer variant.
- `Counter`: the allowed IIO counters. This file uses `0,1` for 82 entries, `0,1,2,3` for 211 entries, and `2,3` for 101 entries.
- `FCMask`, `PortMask`, and `Filter`: extra IIO filters for selected events. The two `LLC_MISSES.PCIE_*` derived metrics use `FCMask`, `PortMask`, and `Filter: ch_mask=0x1f`; completion-buffer inserts also use `FCMask` and `PortMask`.
- `MetricName`, `MetricExpr`, and `ScaleUnit`: used by the two derived metrics `LLC_MISSES.PCIE_READ` and `LLC_MISSES.PCIE_WRITE`, each scaled in `4Bytes`.
- `BriefDescription` and `PublicDescription`: text used by perf listing/help output.
- `Experimental` and `Deprecated`: metadata flags. This file marks 309 events experimental and 175 events deprecated, mostly around fine-grained payload, transaction, and VTD-style variants.

The event families are organized by alias prefix. Major groups include `UNC_IIO_DATA_REQ_BY_CPU`, `UNC_IIO_DATA_REQ_OF_CPU`, `UNC_IIO_PAYLOAD_BYTES_IN`, `UNC_IIO_PAYLOAD_BYTES_OUT`, `UNC_IIO_TXN_IN`, `UNC_IIO_TXN_OUT`, `UNC_IIO_TXN_REQ_BY_CPU`, `UNC_IIO_TXN_REQ_OF_CPU`, `UNC_IIO_COMP_BUF_INSERTS`, `UNC_IIO_COMP_BUF_OCCUPANCY`, `UNC_IIO_MASK_MATCH_AND`, `UNC_IIO_MASK_MATCH_OR`, `UNC_IIO_VTD_ACCESS`, link error/retry events, symbol timing, and clock ticks.

## Control Flow

There is no local runtime control flow. The effective flow is data-driven:

1. Perf's PMU event tooling parses the JSON array for the Cascade Lake X model.
2. Each object is validated and converted into an event alias entry.
3. The model-specific generated table makes aliases available to perf commands on matching systems.
4. When a user selects an alias, perf programs the IIO uncore PMU with the object's event code, umask, filter masks, package scope, and counter restrictions.
5. For `LLC_MISSES.PCIE_READ` and `LLC_MISSES.PCIE_WRITE`, perf evaluates `MetricExpr` by summing the four corresponding `UNC_IIO_DATA_REQ_OF_CPU.*.PART0` through `.PART3` component events.

The repeated data pattern is important: many hardware event codes are shared by a family, while `UMask`, `PortMask`, and the `EventName` suffix select a specific traffic class. For example, event code `0x83` covers IIO data requests of CPU plus payload bytes in, `0x84` covers transaction-in and transaction-request-of-CPU families, `0xC0` covers data requests by CPU plus payload bytes out, and `0xC1` covers transaction-out and transaction-request-by-CPU families.

## Dependencies

This file depends on perf's PMU events JSON schema and the table-generation path under `tools/perf/pmu-events`. Its field names and string formats must match what those generators understand.

The hardware dependency is the Cascade Lake X IIO uncore PMU. The `EventCode`, `UMask`, `Counter`, `FCMask`, `PortMask`, and `Filter` values are meaningful only if they match the processor uncore event definitions. The directory path is also part of the dependency chain: perf must select the `arch/x86/cascadelakex` event set for the running CPU model before these aliases are visible.

## Integration Points

The primary integration point is perf event discovery and selection. Entries should appear through perf event listing for Cascade Lake X and be usable by perf stat-style workflows that monitor uncore I/O traffic. `Unit: IIO` binds every alias to the IIO PMU unit, and `PerPkg: 1` tells perf and users to interpret counts as package-level measurements.

The two derived `LLC_MISSES.PCIE_READ` and `LLC_MISSES.PCIE_WRITE` metrics integrate with perf's metric-expression handling rather than mapping one-to-one to a single raw counter. Their expressions reference other aliases in this same file, so renaming or removing the component `UNC_IIO_DATA_REQ_OF_CPU.MEM_*` events would break those metrics.

The `PART0` through `PART3`, `VTD0`, and `VTD1` suffixes are also integration contracts with users and documentation. They encode which IIO partition, device path, or VTD path the event targets, and several public descriptions explain the PCIe slot/lane interpretation for those suffixes.

## Risks

The highest build-time risk is malformed JSON or an unsupported schema field, which would stop PMU event table generation or drop aliases. The highest runtime risk is a wrong selector value: an incorrect `EventCode`, `UMask`, `Counter`, `FCMask`, `PortMask`, or `Filter` could silently count a different IIO condition.

Interpretation risk is significant because many events differ only by a suffix such as `PART0`, `PART1`, `VTD0`, `MEM_READ`, `PEER_WRITE`, `TXN`, `DATA_REQ`, or `PAYLOAD_BYTES`. Users can easily compare incompatible counts if they mix request counts, transaction counts, and byte payload counts without checking the event family.

Metadata flags need care. A large portion of the table is marked `Experimental`, and many payload byte events are marked `Deprecated`; perf should preserve those flags so users are warned about stability or replacement status. The derived `LLC_MISSES.PCIE_*` names are also potentially misleading unless users notice that they are IIO PCIe bandwidth metrics derived from `UNC_IIO_DATA_REQ_OF_CPU` component events and scaled as 4-byte requests.

## Test/Build Signals

Basic local validation signals from this source are:

- `jq` parses the file successfully and reports 394 event objects.
- All 394 objects have `Unit` equal to `IIO`.
- The only keys present are `BriefDescription`, `Counter`, `Deprecated`, `EventCode`, `EventName`, `Experimental`, `FCMask`, `Filter`, `MetricExpr`, `MetricName`, `PerPkg`, `PortMask`, `PublicDescription`, `ScaleUnit`, `UMask`, and `Unit`.
- Counter constraints are limited to `0,1`, `0,1,2,3`, and `2,3`.
- Exactly two entries define `MetricName`/`MetricExpr` and both use `ScaleUnit: 4Bytes`.

Stronger build signals would come from perf's PMU event generation tests and from checking that `perf list` on a Cascade Lake X-capable environment exposes the IIO aliases and derived metrics. Runtime confidence requires matching hardware or a perf PMU event test harness that can select the Cascade Lake X model.
