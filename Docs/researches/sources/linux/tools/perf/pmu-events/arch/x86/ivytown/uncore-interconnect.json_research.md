# Research: sources/linux/tools/perf/pmu-events/arch/x86/ivytown/uncore-interconnect.json

## Purpose

`uncore-interconnect.json` is the IvyTown x86 perf PMU event description table for package-level uncore interconnect monitoring. It enumerates raw event encodings and user-facing names for the IRP, QPI, R3QPI, and UBOX blocks so perf can expose these hardware counters through generated event aliases instead of requiring users to type event codes, unit masks, counter constraints, and package scope manually.

## Important APIs and Data Structures

The file is a JSON array of 385 event objects. Each object is an event descriptor consumed by the perf PMU events generation pipeline. The recurring schema fields are:

- `EventName`: canonical perf alias, such as `UNC_I_TRANSACTIONS.READS`, `UNC_Q_DIRECT2CORE.SUCCESS_RBT_HIT`, `UNC_R3_CLOCKTICKS`, and `UNC_U_U2C_EVENTS.UMC`.
- `EventCode`: hexadecimal raw hardware event selector where the event has one.
- `UMask`: hexadecimal unit mask for sub-events and filters; many events share an `EventCode` and are distinguished by `UMask`.
- `Counter`: valid programmable counter set for the event, commonly `0,1`, `0,1,2`, `0,1,2,3`, or `0`.
- `Unit`: uncore PMU block name. This file contains `IRP`, `QPI`, `R3QPI`, and `UBOX` records.
- `PerPkg`: set to `1` for all records, indicating package-scoped uncore events.
- `BriefDescription` and `PublicDescription`: short and long text surfaced by perf listing/help paths when present.

The record distribution is 37 `IRP` events, 200 `QPI` events, 127 `R3QPI` events, and 21 `UBOX` events. Optional fields are part of the data model: some clock or mask events omit `EventCode`, and some low-level message events omit descriptions.

## Control Flow

There is no executable control flow in this source file. Its operational flow is data driven:

1. Perf's PMU event tooling reads architecture/model JSON tables for the target CPU family.
2. The parser validates the JSON array and turns each object into generated C table entries or runtime event metadata.
3. At runtime, `perf list` and event parsing expose `EventName` aliases for IvyTown systems.
4. When a user selects one of these aliases, perf maps it to the raw event selector, unit mask, counter constraints, unit, and package scope described here.
5. The kernel perf uncore PMU driver programs the corresponding IRP, QPI, R3QPI, or UBOX hardware counter if the active machine supports that block and counter slot.

The event families also imply measurement workflows. Occupancy events are paired with insert or transaction count events to derive average latency. Message and direct-to-core events provide mutually exclusive masks under common event selectors. Credit-stall and cycles-full events identify backpressure points in interconnect queues.

## Dependencies

This file depends on the perf PMU events JSON schema used under `tools/perf/pmu-events`. It also depends semantically on IvyTown uncore hardware definitions: the event codes, unit masks, counter availability, and package scope must match the processor's IRP, QPI, R3QPI, and UBOX PMON registers.

The table is coupled to the surrounding IvyTown event directory. Related files in the same model directory describe core, cache, memory, power, IO, and metric events. The generated perf tables depend on the architecture mapping that selects the `ivytown` directory for matching CPU model identifiers.

## Integration Points

The primary integration point is perf's event alias generation and lookup path. `EventName`, `EventCode`, `UMask`, and `Unit` become the bridge between a user command such as selecting an `UNC_Q_*` alias and the raw uncore PMU programming performed by the kernel.

The `Unit` field routes events to the correct uncore PMU namespace. `IRP` covers inbound/outbound request paths, cache/write ownership queues, tickles, and write ordering stalls. `QPI` covers link clocks, direct-to-core spawning, QPI messages, link-layer occupancy, credits, and power states. `R3QPI` covers ring/QPI credit, ring transfer, virtual-network, and queue occupancy events. `UBOX` covers uncore box clocks, message delivery, filter matches, lock cycles, PHOLD cycles, RACU requests, and U2C notifications.

Descriptions integrate with user-facing documentation through `perf list --details` style output. Counter constraints integrate with scheduling logic by limiting which hardware counters an event can use.

## Risks

The highest risk is incorrect hardware encoding. A wrong `EventCode`, `UMask`, `Counter`, or `Unit` can silently collect a different hardware signal or fail only on IvyTown systems with the relevant uncore block.

Optional fields require tolerant consumers. This file contains records without `EventCode`, `BriefDescription`, or `PublicDescription`; tooling must not assume every object has a complete descriptive schema. Conversely, missing descriptions reduce the usefulness of generated perf help.

Several events are differentiated only by unit masks under the same event selector, such as direct-to-core success/failure cases and UBOX message types. Copy/paste errors in these masks would make aliases overlap or misrepresent mutually exclusive states.

Some public descriptions encode measurement caveats, such as source-port filtering through IRP PMON filter registers, occupancy counts that must be divided by transaction counts for latency, and retry-sensitive write transaction counts. Losing or mistranscribing those details can lead to plausible but wrong performance analysis.

## Test and Build Signals

Basic validation is that the file parses as JSON and preserves a top-level array of event objects. A useful local signal is:

```sh
python3 -m json.tool sources/linux/tools/perf/pmu-events/arch/x86/ivytown/uncore-interconnect.json >/dev/null
```

Perf build validation should exercise the PMU events generation path. A successful `tools/perf` build indicates the JSON schema was accepted and generated tables compiled.

Runtime signals on supported IvyTown hardware include `perf list` showing aliases from this file, especially representative `UNC_I_*`, `UNC_Q_*`, `UNC_R3_*`, and `UNC_U_*` names. Event use should either program package-level uncore counters successfully or report unsupported PMUs on machines that are not IvyTown-compatible.
