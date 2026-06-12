# Research: sources/linux/tools/perf/pmu-events/arch/x86/skylakex/uncore-memory.json

## Purpose

This JSON file defines Skylake-X integrated memory controller (`iMC`) uncore PMU events. It gives perf symbolic names for DRAM command traffic, memory-controller clocks, page activity, read/write queue behavior, rank and bank CAS activity, throttling, power-save states, and a small set of derived memory metrics.

The file is a large declarative event catalog with 411 records. It is intended to let users select names such as `UNC_M_CAS_COUNT.RD`, `UNC_M_RPQ_OCCUPANCY`, or `LLC_MISSES.MEM_READ` instead of programming raw uncore event codes and masks.

## Important APIs/Data Structures

The top-level structure is a JSON array of event objects. Common fields are `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, `BriefDescription`, and `PublicDescription`. Some entries also use `Experimental`, `ScaleUnit`, `MetricName`, and `MetricExpr`.

All events are scoped to `Unit: "iMC"` and generally set `PerPkg: "1"`, meaning consumers should treat counts as package-level uncore memory-controller data rather than per-thread core PMU data. Most programmable events use counters `0,1,2,3`; `UNC_M_CLOCKTICKS_F` uses the fixed counter. The high-value public aliases `LLC_MISSES.MEM_READ` and `LLC_MISSES.MEM_WRITE` derive from memory-controller CAS read and write counts and use `ScaleUnit: "64Bytes"`.

The event families include `UNC_M_CAS_COUNT.*` for aggregate read/write CAS commands, `UNC_M_ACT_COUNT.*` and `UNC_M_PRE_COUNT.*` for DRAM page open/close behavior, `UNC_M_RD_CAS_RANK*.*` and `UNC_M_WR_CAS_RANK*.*` for per-rank/per-bank CAS breakdowns, `UNC_M_RPQ_*` and `UNC_M_WPQ_*` for read/write pending queue occupancy and inserts, and memory power/throttle records such as `UNC_M_POWER_SELF_REFRESH`, `UNC_M_POWER_CHANNEL_PPD`, and `UNC_M_POWER_THROTTLE_CYCLES.RANK*`.

The file also embeds two metric definitions: `power_channel_ppd` as `(UNC_M_POWER_CHANNEL_PPD / UNC_M_CLOCKTICKS) * 100`, and `power_self_refresh` as `(UNC_M_POWER_SELF_REFRESH / UNC_M_CLOCKTICKS) * 100`.

## Control Flow

There is no executable control flow in the file. Perf's PMU event generation reads each object, validates the JSON schema, and emits event metadata for the Skylake-X model. At runtime, a perf command resolves an event name to the corresponding uncore unit, event code, umask, counter constraints, and optional scaling or metric expression.

The effective measurement flow is event-name lookup, selection of the `iMC` PMU instance and channel/package scope, counter programming with the event code and umask, then post-processing for aliases or metrics. CAS-derived aliases can be converted to byte counts by applying the `64Bytes` scale unit.

## Dependencies

The file depends on Intel Skylake-X uncore memory-controller event encodings and on perf's common pmu-events JSON fields. The catalog assumes an `iMC` PMU with generic counters `0,1,2,3` plus a fixed clock counter for `UNC_M_CLOCKTICKS_F`.

Metric expressions depend on the symbolic events in the same file, especially `UNC_M_CLOCKTICKS`, `UNC_M_POWER_CHANNEL_PPD`, and `UNC_M_POWER_SELF_REFRESH`. Rank and bank events depend on platform topology; not every system will necessarily expose all possible ranks or banks even though the catalog names them.

## Integration Points

This file integrates with perf's event table generation, `perf list` discoverability, and `perf stat -e` or script-based memory bandwidth analysis on Skylake-X systems. The `LLC_MISSES.MEM_READ` and `LLC_MISSES.MEM_WRITE` aliases are likely integration points for higher-level memory bandwidth summaries because they present read and write CAS traffic in cache-line-sized units.

The queue occupancy, major mode, preemption, page activate/precharge, and rank/bank event families provide drill-down points after aggregate memory bandwidth, LLC miss, or memory-stall counters indicate a bottleneck. The power events integrate with platform power analysis by connecting memory-controller activity to self-refresh, power-down, phase or throttle behavior.

## Risks

Many records are marked `Experimental`, so scripts should not assume all names are stable across kernel versions or equally reliable on all steppings. The rank and bank event fanout is large and easy to aggregate incorrectly; summing across all ranks, banks, channels, and sockets requires awareness of duplicated package or channel instances.

CAS counts are command counts, not direct application-level load/store counts. Underfill reads, write major/read major modes, auto-precharge behavior, and partial writes can make simple read/write interpretations misleading. The two metric expressions divide by `UNC_M_CLOCKTICKS`; missing or zero clock counts would make metric evaluation invalid.

## Test/Build Signals

The file parsed as a JSON array with 411 records. The unique unit is `iMC`, and the observed keys are `BriefDescription`, `Counter`, `EventCode`, `EventName`, `Experimental`, `MetricExpr`, `MetricName`, `PerPkg`, `PublicDescription`, `ScaleUnit`, `UMask`, and `Unit`.

Build validation should include pmu-events JSON generation for x86 and checking that representative events such as `UNC_M_CAS_COUNT.RD`, `UNC_M_CLOCKTICKS`, `LLC_MISSES.MEM_READ`, and `power_self_refresh` appear in generated perf event lists on a matching Skylake-X configuration.
