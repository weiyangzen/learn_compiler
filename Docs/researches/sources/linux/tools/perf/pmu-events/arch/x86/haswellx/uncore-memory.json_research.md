# Research: sources/linux/tools/perf/pmu-events/arch/x86/haswellx/uncore-memory.json

## Purpose

This file defines HaswellX integrated memory controller (`iMC`) uncore events for Linux `perf`. It is a JSON array of 325 event descriptors covering DRAM read/write CAS commands, activates, precharges, refreshes, rank-level read/write counts, major modes, queue occupancy, throttling, power states, ECC correctable errors, and VMSE/write-push behavior.

The table lets perf users request named memory-controller events such as `UNC_M_CAS_COUNT.RD`, `UNC_M_MAJOR_MODES.WRITE`, or `UNC_M_RD_CAS_RANK0.BANK3` through symbolic names rather than raw event encodings.

## Important APIs/Data Structures

Each JSON object is a PMU event descriptor. Important fields are:

- `EventName`: symbolic event identifier, usually `UNC_M_*` for memory-controller events, plus derived `LLC_MISSES.MEM_READ` and `LLC_MISSES.MEM_WRITE`.
- `EventCode`: hardware selector for most events.
- `UMask`: selector for sub-events such as read/write, bank, rank, mode, or power state.
- `Counter`: allowed memory-controller counters, consistently `0,1,2,3`.
- `Unit`: always `iMC`, binding records to integrated memory controller PMUs.
- `PerPkg`: always `1`, indicating package-level uncore behavior.
- `ScaleUnit`: present for `LLC_MISSES.MEM_READ` and `LLC_MISSES.MEM_WRITE`, both scaled as `64Bytes`.
- `BriefDescription` and `PublicDescription`: human-readable metadata.

Large event families include `UNC_M_CAS_COUNT`, `UNC_M_ACT_COUNT`, `UNC_M_MAJOR_MODES`, `UNC_M_PRE_COUNT`, `UNC_M_POWER_*`, read/write CAS rank families for ranks 0, 1, 4, 5, 6, and 7, and queue families such as `UNC_M_RPQ_*` and `UNC_M_WPQ_*`.

## Control Flow

The file is declarative. Perf's control path is:

1. Build-time scripts parse the JSON array.
2. Entries are converted into architecture-specific PMU event tables.
3. Runtime event lookup resolves names to event code, unit mask, unit, counter constraints, package scope, and optional scale metadata.
4. Perf programs the iMC PMU counters and reports counts using the description and scale metadata where applicable.

The logical organization is by memory-controller measurement domain. CAS and derived LLC miss entries measure read/write memory commands. Rank and bank families break CAS traffic down by DRAM rank/bank. Major mode and preemption events describe scheduler state inside the controller. Power families describe CKE, throttle, self-refresh, power-down, and DLL-off behavior.

## Dependencies

The file depends on perf's PMU event schema, HaswellX model selection, and kernel uncore PMU support for `iMC`. It also depends on the correctness of HaswellX memory-controller event codes and masks.

The `ScaleUnit` values for the two derived LLC miss events depend on the assumption that each counted memory read/write request represents 64 bytes. Consumers that calculate bandwidth need to preserve that scaling.

## Integration Points

Integration points include:

- Perf's PMU event generation scripts under `tools/perf/pmu-events`.
- Perf list/help output that surfaces event descriptions.
- Perf stat calculations for memory bandwidth and CAS traffic, especially the `ScaleUnit`-annotated derived LLC miss aliases.
- HaswellX iMC uncore PMU drivers that expose per-package memory controller channels.
- Tooling that groups events by `Unit` and event-name prefix for documentation or metric generation.

## Risks

This is a high-cardinality file with many repeated rank/bank patterns. Copy/paste drift is the main data risk: a wrong bank mask or rank suffix could produce plausible but incorrect measurements. The file also omits some rank numbers in the summarized families, so consumers should not infer contiguous rank coverage without reading the event names.

`LLC_MISSES.MEM_READ` and `LLC_MISSES.MEM_WRITE` are derived from memory-controller CAS counts, not core LLC miss events. Users and higher-level metrics must avoid conflating those package/channel counts with core-local cache misses.

Power and throttling events share the iMC unit but count different notions of cycles or state occupancy. Combining them with command counts requires careful normalization against memory-controller clock events such as `UNC_M_CLOCKTICKS` or `UNC_M_DCLOCKTICKS`.

## Test/Build Signals

The file parsed successfully with `jq`, contains 325 event objects, and all events use the `iMC` unit. Schema coverage includes `BriefDescription`, `Counter`, `EventCode`, `EventName`, `PerPkg`, `PublicDescription`, `ScaleUnit`, `UMask`, and `Unit`. Useful build/test signals are successful perf PMU event generation, no duplicate-name validation failures, and expected `perf list` entries for major families such as `UNC_M_CAS_COUNT`, `UNC_M_MAJOR_MODES`, and `UNC_M_POWER_*`.

