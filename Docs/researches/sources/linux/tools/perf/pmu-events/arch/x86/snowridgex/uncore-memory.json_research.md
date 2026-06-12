# Research: sources/linux/tools/perf/pmu-events/arch/x86/snowridgex/uncore-memory.json

## Purpose

This JSON file defines Snow Ridge X integrated memory-controller PMU events for perf. It exposes uncore memory traffic, DRAM command, queue occupancy, throttling, parity, and power-state counters so perf can name and encode memory-controller measurements without users supplying raw event selectors.

## Important APIs and Data Structures

The file is an array of 63 event records. Important schema fields are `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, `Unit`, `PerPkg`, `ScaleUnit`, `MetricName`, and `MetricExpr`. Most records use `Unit: "iMC"` with package-scoped counting; `UNC_M_CLOCKTICKS_FREERUN` uses `Unit: "imc_free_running"`. The `LLC_MISSES.MEM_READ` and `LLC_MISSES.MEM_WRITE` aliases scale memory-controller CAS counts as `64Bytes`. Two metric records, `power_channel_ppd` and `power_self_refresh`, derive percentages from `UNC_M_POWER_CHANNEL_PPD` or `UNC_M_POWER_SELF_REFRESH` divided by `UNC_M_CLOCKTICKS`.

## Control Flow

At build time, perf's PMU-event table generation treats each object as a declarative event definition. At runtime, a user-facing event such as `UNC_M_CAS_COUNT.RD` resolves to its `EventCode`/`UMask`, is constrained to counters `0,1,2,3`, and is programmed against the matching uncore memory-controller PMU unit. Metric expressions refer back to event names in the same file and are evaluated after raw counts are collected.

## Dependencies

The entries depend on Snow Ridge X uncore PMU naming and selector semantics. They also depend on consistent perf JSON field handling for uncore units, package scope via `PerPkg`, counter masks, byte scale units, and metric expressions. The derived LLC miss aliases depend on the documented relationship between memory-controller CAS reads/writes and cacheline-sized memory traffic.

## Integration Points

These events integrate with perf list/stat/report flows for Snow Ridge X systems. They complement core virtual-memory and pipeline events by providing off-core memory-controller visibility. The `iMC` and `imc_free_running` unit names are the handoff points to the kernel PMU device names that perf must discover on the target machine.

## Risks

The largest risk is semantic drift between event aliases and hardware behavior: `LLC_MISSES.*` names are derived from CAS traffic and may be interpreted as cache misses even though the source counter is the memory controller. Queue occupancy and throttle counters are uncore/package scoped, so per-thread attribution would be misleading. Metric expressions can fail or report wrong percentages if `UNC_M_CLOCKTICKS` is unavailable, multiplexed differently, or not counted over the same interval.

## Test/Build Signals

Build validation should confirm the JSON parses as an array and all referenced metric event names exist in this file. Runtime signals include `perf list` showing the `UNC_M_*` and `LLC_MISSES.*` names on Snow Ridge X, `perf stat` accepting the `iMC` events, and derived metrics producing sane percentages for channel power-down and self-refresh residency.
