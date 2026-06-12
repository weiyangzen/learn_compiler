# Research: sources/linux/tools/perf/pmu-events/arch/x86/sierraforest/uncore-interconnect.json

## Purpose

This file defines Sierra Forest uncore interconnect PMU events for Linux `perf`. It covers mesh-to-memory, mesh-to-UPI, UPI link, IRP, MDF, B2HOT, and UBOX event records used to observe package interconnect behavior, directory outcomes, direct-to-core/direct-to-UPI routing, UPI flits, snoop responses, event messages, and related occupancy or insert counters.

The file contains 167 JSON event records across units `B2CMI`, `B2HOT`, `B2UPI`, `IRP`, `MDF`, `UBOX`, and `UPI`.

## Important APIs/Data Structures

The data structure is a JSON array of raw perf PMU event objects. Common fields are:

- `EventName`: user-visible event selector, such as `UNC_B2CMI_CLOCKTICKS`, `UNC_B2CMI_DIRECTORY_HIT.DIRTY`, `UNC_UPI_TxL_FLITS.ALL_DATA`, `UNC_UPI_RxL_FLITS.*`, `UNC_I_SNOOP_RESP.*`, and `UNC_U_EVENT_MSG.*`.
- `EventCode`: event select value for the uncore PMU block.
- `UMask`: sub-event or traffic-class selector for most families.
- `Counter`: allowed counters, typically `0,1,2,3`.
- `Unit`: uncore PMU block. Counts by unit are 79 `B2CMI`, 67 `UPI`, 13 `IRP`, 5 `UBOX`, and one each for `B2HOT`, `B2UPI`, and `MDF`.
- `PerPkg`: package-level counting marker.
- `Experimental`: present on 123 records, mostly in detailed directory, tag, UPI header-match, and message families.
- `BriefDescription` and optional `PublicDescription`: event descriptions used by perf listings and generated metadata.

Major families include B2CMI direct routing and directory events, B2CMI memory read/write and prefetch CAM activity, tag hit/miss breakdowns, IRP cache/FAF/snoop/transaction events, UBOX event messages, UPI clock/power events, and UPI receive/transmit flit or header-match events.

## Control Flow

The file is declarative. Perf's effective flow is:

1. Load each JSON object from the Sierra Forest architecture event directory.
2. Use `Unit` to bind the event to the correct uncore PMU type.
3. Encode the requested event from `EventCode`, `UMask`, and counter constraints.
4. Schedule package-level counters and collect raw counts.
5. Feed the counts either directly to users or into derived metrics such as UPI transmit bandwidth.

Within the data, families encode flow-like distinctions. B2CMI records separate direct-to-core/direct-to-UPI taken and not-taken cases, directory hit/miss/update states, memory read/write classes, prefetch CAM activity, and tag outcomes. UPI records separate receive versus transmit, flit classes, header-match classes, and power states.

## Dependencies

This file depends on perf's PMU event JSON schema and Sierra Forest uncore PMU driver support for the listed interconnect units. Hardware support is required for the specific event encodings, package-level aggregation, and counter constraints.

Derived metrics depend on several names in this file. For example, `srf-metrics.json` uses `UNC_UPI_TxL_FLITS.ALL_DATA` with `duration_time` to calculate UPI data transmit bandwidth. Other users may combine B2CMI, UPI, IRP, or UBOX events with cache and memory-controller events to correlate routing, directory state, snoops, and link traffic.

## Integration Points

This file is the raw interconnect layer of the Sierra Forest perf catalog. It integrates with:

- `srf-metrics.json`, especially metrics that summarize UPI bandwidth or use uncore clocking.
- Cache/home-agent events in `uncore-cache.json`, since CHA transactions often need interconnect context for remote/local, snoop, directory, and link behavior.
- Memory and I/O uncore files that observe endpoints of traffic flowing through B2CMI, B2UPI, IRP, UPI, and UBOX.
- Perf's event listing, parser, scheduler, and package-level uncore aggregation.

The unit names are central integration points. `B2CMI` describes mesh-to-memory interactions, `UPI` describes link-level receive/transmit behavior, `IRP` covers intermediate request path activity, and `UBOX` exposes package event-message signals.

## Risks

Many records are experimental: 123 of 167 entries carry `Experimental: "1"`. That raises compatibility and interpretation risk for automated tooling or documentation that assumes stable names and semantics.

Several event groups share the same `EventCode` and differ only by `UMask`, so mask mistakes can produce plausible but wrong measurements. Directory state names, direct-to-core/direct-to-UPI routing terms, and UPI flit/header classes are hardware-specific; interpreting them without the matching platform context can lead to incorrect conclusions.

Scheduling pressure is also likely when collecting multiple interconnect events because most units expose only counters `0,1,2,3`. Metrics that combine many UPI or B2CMI records may need multiplexing. Package-level aggregation can obscure which link, tile, or route is responsible for traffic unless perf exposes per-instance views.

## Test/Build Signals

The file is valid JSON with 167 records. The observed schema keys are `BriefDescription`, `Counter`, `EventCode`, `EventName`, `Experimental`, `PerPkg`, `PublicDescription`, `UMask`, and `Unit`.

Build validation should confirm successful pmu-events generation and correct registration of all unit names. Runtime checks should include `perf list` visibility and representative `perf stat` collection for `UNC_B2CMI_CLOCKTICKS`, `UNC_B2CMI_DIRECT2CORE_TAKEN`, `UNC_UPI_CLOCKTICKS`, `UNC_UPI_TxL_FLITS.ALL_DATA`, `UNC_UPI_RxL_FLITS.*`, `UNC_I_SNOOP_RESP.*`, and `UNC_U_EVENT_MSG.*` on Sierra Forest hardware.
