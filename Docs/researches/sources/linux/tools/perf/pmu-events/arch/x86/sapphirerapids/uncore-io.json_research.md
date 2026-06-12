# Research: sources/linux/tools/perf/pmu-events/arch/x86/sapphirerapids/uncore-io.json

## Purpose

This file is a declarative perf PMU event table for Sapphire Rapids uncore I/O monitoring. It defines hardware event aliases for the IIO, M2PCIe, and IIO free-running units so perf's PMU event tooling can expose readable event names instead of requiring users to program raw event, umask, counter, and mask fields manually.

The table contains 383 JSON event objects. The entries cover IIO bandwidth and clock counters, PCIe completion buffer activity, CPU/PCIe data and transaction requests, inbound arbitration, IOMMU/PWT activity, target matching, outbound request issuance, and M2PCIe credit/queue behavior.

## Important APIs and Data Structures

The primary data structure is a top-level JSON array. Each element is an event descriptor object with perf PMU event-map fields:

- `EventName`: public perf alias, such as `UNC_IIO_CLOCKTICKS`, `UNC_IIO_DATA_REQ_BY_CPU.MEM_READ.PART0`, or `UNC_M2P_RxC_INSERTS.ALL`.
- `EventCode`: raw event selector value, for example `0xff` for free-running IIO events, `0xc0`/`0xc1`/`0x83`/`0x84` for many IIO request counters, and `0x10`/`0x11` for M2PCIe receive-channel counters.
- `UMask`: unit mask selecting a subevent, lane/part, credit class, channel, request type, or aggregate.
- `Counter`: valid counter set. Most programmable entries use `0,1,2,3`; some M2PCIe entries use `0,1` or `2,3`; free-running bandwidth entries bind to fixed counters `1` through `16`.
- `Unit`: PMU unit namespace. This file uses `IIO` for 214 entries, `M2PCIe` for 152 entries, and `iio_free_running` for 17 entries.
- `PerPkg`: package-scoped marker used throughout the file.
- `PortMask`: IIO part/lane selector for events that can be filtered by PCIe/IIO partition.
- `FCMask`: flow-control selector used by completion-buffer and several request events.
- `BriefDescription` and `PublicDescription`: short and expanded user-facing documentation strings.
- `Experimental`: marker present on 296 entries, signaling events whose behavior or availability should be treated cautiously.

The naming scheme is also part of the data contract. Prefixes such as `UNC_IIO_` and `UNC_M2P_` identify the uncore block, while dot suffixes identify subevents, request classes, parts, UPI channels, cache classes, or aggregate selectors.

## Control Flow

There is no executable control flow in this JSON file. Its effective control flow is the build-time and run-time consumption path used by perf:

1. perf's PMU event generation tooling reads architecture-specific JSON tables under `tools/perf/pmu-events/arch/x86`.
2. Each object is parsed as one event alias and converted into generated event-map data.
3. At run time, perf selects the Sapphire Rapids event map on matching hardware and exposes these aliases through event listing and event parsing.
4. When a user asks for an alias, perf resolves the descriptor into raw PMU configuration fields such as `EventCode`, `UMask`, `Counter`, `PortMask`, and `FCMask`.
5. The kernel PMU driver ultimately programs the matching uncore PMU instance, subject to the unit, package scope, available counters, and any port or flow-control masks.

The event families are structured for selection by progressively narrower filters. For example, many events include an `ALL_PARTS` aggregate plus `PART0` through `PART7` variants, and M2PCIe credit events split local/remote, dedicated/shared, UPI channel, and credit class selectors across separate aliases.

## Dependencies

This file depends on perf's PMU event JSON schema and the Sapphire Rapids uncore PMU implementation understanding the encoded fields. It is data-only, but its correctness relies on:

- perf's event-table parser accepting the field names and string-valued numeric encodings used here.
- Sapphire Rapids model matching selecting the containing `sapphirerapids` event directory.
- uncore PMU drivers exposing units compatible with `IIO`, `M2PCIe`, and `iio_free_running`.
- hardware documentation matching the `EventCode`, `UMask`, `PortMask`, `FCMask`, and fixed-counter assignments.
- related perf tooling preserving event names, descriptions, and experimental markers in generated output.

No local source code is imported by this file directly; the dependencies are implicit through perf's pmu-events build pipeline and runtime event resolution.

## Integration Points

The immediate integration point is the Sapphire Rapids x86 PMU event directory. This file contributes the I/O uncore subset of that platform's event database and is combined with other JSON files in the same architecture/model tree during perf event-map generation.

At the user-facing layer, the event names become perf aliases usable with commands such as event listing, stat collection, and other perf workflows that accept PMU event names. `BriefDescription` and `PublicDescription` feed help/listing output and make raw IIO/M2PCIe events discoverable.

The `Unit` field is a key integration boundary. Entries marked `IIO` target programmable IIO PMUs, `M2PCIe` entries target the M2PCIe block, and `iio_free_running` entries target fixed/free-running counters. The `PerPkg` marker ties these uncore events to package-level accounting rather than core-local PMU semantics.

## Risks

The main risk is silent semantic drift between this table and the hardware or kernel PMU driver. A wrong event code, umask, port mask, flow-control mask, or counter set can produce plausible-looking but incorrect measurements.

The repeated part-based entries create copy/paste risk. Many aliases differ only by `PARTn`, `PortMask`, `UMask`, or fixed `Counter`; a single mismatched field could affect one lane or partition while neighboring events remain correct.

The free-running bandwidth descriptions for both inbound and outbound event groups use the same wording about data sent from the IO agent to the SOC. If that text is intentional, it should match the hardware definition; if not, the outbound aliases may confuse users about directionality.

Experimental coverage is high: 296 of 383 entries carry `Experimental`. Tools and users should avoid treating all aliases as equally stable, especially for derived analysis or automated regressions.

There is also availability risk. Uncore PMU topology, PCIe lane population, package count, and IOMMU configuration can make an alias valid in the table but unavailable, zero, or hard to interpret on a specific system.

## Test and Build Signals

Useful validation signals for this file are schema, generation, and runtime discovery checks:

- JSON validity: parse the file as a top-level array and verify every object has at least `EventName`, `EventCode`, `Unit`, and `BriefDescription`.
- Event-map generation: run the perf pmu-events generation path and ensure this file produces generated aliases without parser warnings.
- Name uniqueness: verify no duplicate `EventName` entries are emitted for the Sapphire Rapids event map.
- Field consistency: spot-check repeated families so `PART0` through `PART7` entries use consistent `PortMask`, `UMask`, and descriptions, and free-running bandwidth counters map monotonically to counters `1` through `16`.
- perf listing: on Sapphire Rapids hardware or an appropriate test fixture, confirm representative aliases from `IIO`, `M2PCIe`, and `iio_free_running` appear in perf event listings.
- Runtime collection: smoke-test a small set of aliases such as `UNC_IIO_CLOCKTICKS`, `UNC_IIO_CLOCKTICKS_FREERUN`, a `UNC_IIO_DATA_REQ_*` part event, and an `UNC_M2P_RxC_*` event to confirm the kernel accepts the generated encodings.

