# Research: sources/linux/tools/perf/pmu-events/arch/x86/graniterapids/uncore-interconnect.json

## Purpose

This file defines Granite Rapids uncore interconnect PMU events for Linux perf's pmu-events database. It is a JSON array of 203 event descriptors covering package-scoped fabric, mesh, UPI, B2CMI, B2HOT, B2UPI, IRP, MDF, and UBOX-style activity rather than executable control logic.

The events let perf users name interconnect counters such as directory hits and misses, direct-to-core/direct-to-UPI behavior, mesh data fabric queue pressure, UPI flits, snoop responses, and uncore clockticks.

## Important APIs/Data Structures

Each array entry is a perf event descriptor object. Important fields are:

- `EventName`: user-facing perf event alias, mostly `UNC_*` names with dotted variants for sub-events.
- `EventCode` and optional `UMask`: hardware selector values consumed by perf's PMU event table generator.
- `Unit`: the uncore PMU block, including `B2CMI`, `B2HOT`, `B2UPI`, `IRP`, `MDF`, `UBOX`, and `UPI`.
- `Counter`: allowed programmable counters, either `0,1,2,3` or, for some units, `0,1`.
- `PerPkg`: package scope marker; all events in this file are package-scoped.
- `BriefDescription`, occasional `PublicDescription`, and frequent `Experimental`: metadata surfaced by perf list/help and tooling.

Prominent event families include `UNC_B2CMI_DIRECTORY_HIT`, `UNC_B2CMI_DIRECTORY_MISS`, `UNC_B2CMI_DIRECTORY_UPDATE`, `UNC_B2CMI_IMC_READS`, `UNC_B2CMI_IMC_WRITES`, `UNC_MDF_RxR_*`, `UNC_MDF_TxR_*`, `UNC_UPI_RxL_*`, `UNC_UPI_TxL_*`, and `UNC_U_EVENT_MSG`.

## Control Flow

There is no runtime control flow in the JSON itself. At build time, perf's pmu-events machinery parses the array, validates field names and JSON syntax, and emits event tables. At runtime, perf resolves a requested event alias to the descriptor's `EventCode`, `UMask`, `Unit`, package scope, and counter constraints, then programs the matching uncore PMU.

The dotted event names encode selection variants. For example, directory hit and miss families share an event code while changing `UMask` values for clean/dirty and A/I/S states.

## Dependencies

This data depends on perf's PMU event schema and on Granite Rapids uncore PMU support recognizing the `Unit` names used here. It also depends on the kernel/perf JSON converter accepting fields such as `PerPkg`, `Experimental`, `PublicDescription`, `EventCode`, `UMask`, and `Counter`.

Hardware dependency is strong: the encoded events are only meaningful on Granite Rapids platforms with matching uncore PMUs and counter layouts.

## Integration Points

The file integrates with `tools/perf/pmu-events` architecture maps for x86 Granite Rapids. Generated perf tables use it to populate `perf list` and allow event names like `UNC_UPI_RxL_FLITS.*` or `UNC_B2CMI_DIRECTORY_HIT.*` in `perf stat` and related commands.

The `Unit` field is the main integration boundary with kernel-exposed uncore PMU instances; `PerPkg` tells perf these events aggregate at package level rather than per logical CPU.

## Risks

Many entries are marked `Experimental`, so downstream users should treat those events as less stable or less validated than non-experimental entries. Shared `EventCode` values with many `UMask` variants raise the risk of copy/paste errors, especially in directory state and UPI header-match groups.

The file also contains closely related aliases with near-identical descriptions, such as base and `.EGRESS` direct-to-UPI not-taken events. Consumers that group by event code alone may collapse semantically distinct aliases.

## Test/Build Signals

The file is valid JSON and contains 203 event descriptors. Useful build signals are successful perf pmu-events JSON parsing and generated event-table compilation. Useful behavioral signals are `perf list` showing the Granite Rapids uncore interconnect aliases and `perf stat` accepting representative events from each `Unit` on matching hardware.
