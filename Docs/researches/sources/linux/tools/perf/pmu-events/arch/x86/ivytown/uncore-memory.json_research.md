# Research: sources/linux/tools/perf/pmu-events/arch/x86/ivytown/uncore-memory.json

## Purpose

This file defines IvyTown integrated memory controller (`iMC`) uncore events for perf. It covers DRAM activation, CAS and precharge activity, refresh, ECC corrections, major memory-controller modes, channel and rank power states, read and write queue behavior, rank/bank CAS distribution, and memory-controller throttling.

## Important APIs/data structures

The source is a JSON array of 198 perf event descriptor objects. Common fields are `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, `BriefDescription`, and optional `PublicDescription`.

Every entry uses `Unit: "iMC"` and `PerPkg: "1"`, with most events available on counters `0,1,2,3`. Key event families include `UNC_M_ACT_COUNT`, `UNC_M_CAS_COUNT`, `UNC_M_PRE_COUNT`, `UNC_M_DRAM_REFRESH`, `UNC_M_ECC_CORRECTABLE_ERRORS`, `UNC_M_MAJOR_MODES`, `UNC_M_POWER_*`, `UNC_M_RD_CAS_RANK*`, `UNC_M_WR_CAS_RANK*`, `UNC_M_RPQ_*`, `UNC_M_WPQ_*`, and `UNC_M_WMM_TO_RMM`.

The rank/bank families are the largest data structures in the file: each rank from 0 through 7 has separate read and write CAS events for banks 0 through 7, allowing distribution analysis across DRAM topology.

## Control flow

This file has declarative data only. Perf's pmu-events processing reads the array, indexes entries by `EventName`, and emits metadata that lets runtime perf commands program iMC event select and unit-mask fields.

The naming convention carries much of the selection logic. For example, `UNC_M_CAS_COUNT.RD`, `.WR`, `.RD_RMM`, and `.WR_WMM` are all the same event code family with different masks; `UNC_M_RD_CAS_RANK3.BANK5` selects one rank/bank combination; and `UNC_M_MAJOR_MODES.READ` selects cycles in a specific memory-controller mode.

## Dependencies

The descriptors depend on perf's JSON PMU table format, IvyTown's iMC PMU event encodings, and the uncore PMU driver exposing an `iMC` unit with four generic counters. Several descriptions assume platform capabilities such as ECC DRAM, rank/bank topology, read-major and write-major controller modes, and power-management states.

## Integration points

The file integrates with `perf list` and perf event lookup for IvyTown memory-controller events. It can support memory bandwidth estimates via CAS counts, page behavior analysis via activation and precharge counts, reliability monitoring via ECC correction counts, and power/thermal investigations via throttling and CKE/self-refresh events.

These raw events can also feed metric formulas outside this file. The rank/bank entries are especially useful for diagnosing imbalanced memory placement or channel pressure when combined with per-channel PMU instances.

## Risks

Several event names represent different measurement domains: commands, cycles, queue insertions, occupancy, errors, and mode residency. Mixing those without normalization can produce misleading derived metrics. Some events are hardware-topology dependent; rank or bank events may be uninformative if the installed DIMM topology does not expose the selected rank.

The file also has subtle naming overlap. `UNC_M_ACT_COUNT.BYP` has a brief description mentioning writes, while other entries distinguish read and write activation. Consumers should rely on event code, mask, and Intel semantics rather than brief text alone.

## Test/build signals

The basic build signal is that the JSON parses to 198 entries and all entries have `Unit: "iMC"`. Perf pmu-events validation should catch malformed masks, missing event names, and schema violations. Runtime signals include `perf list` showing `UNC_M_*` events for IvyTown and `perf stat` being able to count representative CAS, clocktick, and queue events on a system with the iMC uncore PMU enabled.
