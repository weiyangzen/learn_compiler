# Research: sources/linux/tools/perf/pmu-events/arch/x86/skylakex/uncore-io.json

## Purpose

This file is a perf PMU event table for Intel Skylake-X uncore IIO monitoring. It defines 394 JSON event records consumed by the perf PMU events pipeline so user-facing event names such as `UNC_IIO_DATA_REQ_OF_CPU.MEM_READ.PART0` can be translated into the raw event code, umask, counter constraints, package scope, and IIO-specific masks needed to program the hardware counters.

The table covers PCIe/IIO traffic controller activity, including IIO clockticks, completion buffer inserts and occupancy, data requests by and of the CPU, payload byte events, transaction events, link retries and corrected errors, mask-match helpers, and VT-d access/occupancy events. Two top-level metric aliases, `LLC_MISSES.PCIE_READ` and `LLC_MISSES.PCIE_WRITE`, aggregate the four PCIe parts for read/write bandwidth-style accounting.

## Important APIs and Data Structures

The data structure is a single JSON array of event objects. Each object uses the perf PMU event schema keys rather than declaring functions or code-level APIs:

- `EventName`: the symbolic perf event or metric-facing name.
- `EventCode`: raw hardware event select value, with the file using codes such as `0x83`, `0x84`, `0xC0`, `0xC1`, `0xC2`, and `0xD5` for the main repeated event families.
- `UMask`: unit mask selecting a request, transaction, payload, or buffer subtype.
- `Counter`: allowed IIO counter indices. The file uses `0,1`, `2,3`, and `0,1,2,3` constraints.
- `Unit`: always `IIO`, tying every event to the integrated I/O uncore PMU unit.
- `PerPkg`: always `1`, indicating package-level counting semantics.
- `PortMask`: selects IIO ports or parts, commonly `0x01`, `0x02`, `0x04`, `0x08`, plus `0x10`/`0x20` for VT-d-related slots and `0x0f` for all parts.
- `FCMask`: flow-control mask, commonly `0x07` for broad traffic classes and narrower masks such as `0x04` for completion-data events.
- `Filter`: present only on the PCIe read/write metric aliases, with `ch_mask=0x1f`.
- `MetricName`, `MetricExpr`, and `ScaleUnit`: present only for `LLC_MISSES.PCIE_READ` and `LLC_MISSES.PCIE_WRITE`; both use `ScaleUnit: 4Bytes`.
- `BriefDescription` and `PublicDescription`: human-readable metadata shown by perf tooling.
- `Experimental` and `Deprecated`: stability flags. The file contains 309 experimental entries and 175 deprecated entries.

The principal event families are systematic cross-products of direction, traffic type, and endpoint selector:

- `UNC_IIO_DATA_REQ_BY_CPU.*` and `UNC_IIO_DATA_REQ_OF_CPU.*` count 4-byte request units.
- `UNC_IIO_PAYLOAD_BYTES_IN.*` and `UNC_IIO_PAYLOAD_BYTES_OUT.*` count payload-byte traffic and are deprecated in this file.
- `UNC_IIO_TXN_IN.*`, `UNC_IIO_TXN_OUT.*`, `UNC_IIO_TXN_REQ_BY_CPU.*`, and `UNC_IIO_TXN_REQ_OF_CPU.*` count transaction-level traffic and are also the largest deprecated region.
- Endpoint suffixes include `PART0` through `PART3` for PCIe parts/lanes and `VTD0`/`VTD1` for VT-d paths.

## Control Flow

There is no executable control flow in this source. Runtime behavior is data-driven:

1. Perf's PMU event generation/build tooling reads this JSON array as part of the Skylake-X architecture event catalog.
2. Each object is normalized into generated event metadata for the `IIO` PMU unit.
3. When a user asks perf to list or measure one of these symbolic names, perf resolves the name to the corresponding `EventCode`, `UMask`, `Counter`, `PortMask`, `FCMask`, and optional `Filter`.
4. For metric aliases, perf evaluates `MetricExpr` by scheduling the named component events and applying `ScaleUnit` to present the result.

The file's internal organization is mostly declarative repetition. For example, many event groups reuse the same `EventCode` and `UMask` while changing only `PortMask` and the event-name suffix from `PART0` to `PART3`, `VTD0`, or `VTD1`.

## Dependencies

This file depends on perf's PMU event JSON schema and the parser/generator that understands keys such as `EventName`, `EventCode`, `UMask`, `Counter`, `PerPkg`, `PortMask`, `FCMask`, `MetricExpr`, `ScaleUnit`, `Experimental`, and `Deprecated`.

It also depends on Skylake-X uncore IIO hardware semantics. The numeric event codes, masks, counter constraints, port masks, and package scoping must match the IIO PMU programming model for this CPU family. The metric aliases depend on the component events named in their `MetricExpr` being present in the same generated event namespace.

No project-local code is imported by this file directly; integration happens through the perf PMU events data ingestion path.

## Integration Points

The source path places this table under `tools/perf/pmu-events/arch/x86/skylakex`, so it integrates specifically with the x86 Skylake-X perf event catalog. Its `Unit: IIO` values connect the records to the uncore IIO PMU rather than core PMUs or other uncore units.

User-visible integration points include:

- `perf list`, where these names and descriptions can be exposed for Skylake-X systems.
- `perf stat` and related perf measurement commands, where symbolic events are resolved into raw PMU encodings.
- Metric handling for `LLC_MISSES.PCIE_READ` and `LLC_MISSES.PCIE_WRITE`, whose expressions aggregate four `UNC_IIO_DATA_REQ_OF_CPU` part events.
- Hardware filters/masks, where `PortMask`, `FCMask`, and `Filter` values are passed through to the PMU event encoding layer.

The table also provides a compatibility surface for existing scripts that rely on exact event names. Renaming, removing, or changing stability flags for these entries can affect downstream perf command lines even though the file contains only data.

## Risks

The main risk is incorrect hardware encoding. A wrong `EventCode`, `UMask`, `PortMask`, `FCMask`, or `Counter` field can silently produce invalid measurements or make a valid event unschedulable on the intended counters.

The systematic repetition creates copy/paste risk. Many rows differ only by suffix and `PortMask`; a mismatch between `PART1` and `PortMask: 0x02`, for example, would be easy to miss in review. The metric aliases are also sensitive to exact event names in `MetricExpr`; any component rename must update the expression or metric resolution will fail.

The many `Experimental` and `Deprecated` flags mean consumers should be careful about assuming long-term stability. In this file, 309 entries are experimental and 175 are deprecated, so the durable event surface is much smaller than the full 394-record table suggests.

Semantic risk also exists around units. Request events describe 4-byte request granularity, while payload and transaction families count different quantities. Treating all families as directly comparable bandwidth counters would be misleading without checking `BriefDescription`, `PublicDescription`, and `ScaleUnit`.

## Test and Build Signals

The file is syntactically valid JSON: `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/skylakex/uncore-io.json` returned `394`.

Schema inspection with `jq` found the keys `BriefDescription`, `Counter`, `Deprecated`, `EventCode`, `EventName`, `Experimental`, `FCMask`, `Filter`, `MetricExpr`, `MetricName`, `PerPkg`, `PortMask`, `PublicDescription`, `ScaleUnit`, `UMask`, and `Unit`.

Direct summary checks found:

- 394 total event records.
- 2 records with `MetricName`, both the PCIe read/write aliases.
- 2 records with `Filter`, both using `ch_mask=0x1f`.
- 192 records with `PublicDescription`.
- 309 records marked `Experimental`.
- 175 records marked `Deprecated`.
- Counter constraints limited to `0,1`, `2,3`, and `0,1,2,3`.

No full perf build or runtime hardware validation was run for this research item. The strongest available signal from this scoped inspection is that the listed source file parses cleanly and has internally consistent perf PMU event-table structure.
