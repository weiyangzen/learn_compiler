# Research: sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/uncore-memory.json

## Purpose

`uncore-memory.json` defines Cascade Lake Xeon memory-controller PMU aliases and derived memory-bandwidth records for Linux perf. It is a declarative event table for the integrated memory controller (`iMC`) uncore PMU, covering DRAM commands, read/write queues, major modes, power-related memory states, rank and bank CAS activity, sideband activity, ECC, and Intel Optane DC persistent memory (`PMM`) command and bandwidth events.

## Important APIs/data structures

The top-level structure is a JSON array with 509 objects. Most objects are raw PMU event aliases with `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, and description fields. All entries declare `Unit: iMC` and `PerPkg: 1`; 508 entries use counters `0,1,2,3`, while `UNC_M_CLOCKTICKS_F` uses the fixed memory-controller counter.

Important event families include `UNC_M_CAS_COUNT`, `UNC_M_ACT_COUNT`, `UNC_M_PRE_COUNT`, `UNC_M_MAJOR_MODES`, `UNC_M_MAJMODE2`, `UNC_M_RPQ_*`, `UNC_M_WPQ_*`, `UNC_M_POWER_*`, `UNC_M_SB_*`, `UNC_M_TAGCHK`, rank-specific `UNC_M_RD_CAS_RANK0` through `UNC_M_RD_CAS_RANK7`, and matching `UNC_M_WR_CAS_RANK*` families. PMM-specific records include `UNC_M_PMM_CMD1`, `UNC_M_PMM_CMD2`, `UNC_M_PMM_MAJMODE1`, `UNC_M_PMM_RPQ_*`, `UNC_M_PMM_WPQ_*`, and `UNC_M_PMM_BANDWIDTH.*`. The file also contains bandwidth-facing aliases such as `LLC_MISSES.MEM_READ`, `LLC_MISSES.MEM_WRITE`, and a metric-style `UNC_M_PMM_BANDWIDTH.TOTAL` with `MetricExpr`.

## Control flow

There is no executable control flow in this file. Perf's pmu-events generator parses the array, converts each object into generated event metadata, and exposes matching aliases on Cascade Lake Xeon systems. At runtime, a user-facing name such as `UNC_M_CAS_COUNT.RD` is resolved to the memory-controller PMU event selector, umask, counter constraints, and package scope. Related variants are encoded by reusing an `EventCode` and changing `UMask` and the `EventName` suffix, especially for rank, bank, queue, and PMM command variants.

## Dependencies

This file depends on perf's JSON PMU event schema, the Cascade Lake Xeon x86 model mapping, and kernel/perf support for the `iMC` uncore PMU. The hardware meanings of `EventCode`, `UMask`, fixed counter usage, rank/bank suffixes, and PMM queue events come from the processor uncore PMU specification. The metric-style PMM total bandwidth entry depends on perf's metric expression parser and on sibling aliases `UNC_M_PMM_RPQ_INSERTS` and `UNC_M_PMM_WPQ_INSERTS`.

## Integration points

The primary integration point is the `tools/perf/pmu-events` generation path, which turns this JSON into compiled perf event maps. `Unit: iMC` routes aliases to memory-controller PMU devices, and `PerPkg: 1` tells perf and users that counts are package-scoped uncore values rather than per-thread core events. `ScaleUnit` on bandwidth records integrates with perf display formatting, while `MetricName` and `MetricExpr` let a PMM aggregate appear as a selectable derived metric.

## Risks

The file has many near-duplicate entries, so copy/paste drift in rank numbers, bank suffixes, event codes, or masks is the largest maintenance risk. PMM events and experimental entries may only be meaningful on systems with the relevant memory technology and firmware exposure. Derived bandwidth records can be misread if users ignore scaling, package scope, channel topology, or memory-controller aggregation. Any alias rename can break perf scripts or metric expressions that refer to existing names.

## Test/build signals

Useful structural checks are that the file parses as JSON, contains 509 objects, and preserves `Unit: iMC` plus `PerPkg: 1` on every entry. Perf build validation should include pmu-events table generation for x86 without schema or metric-expression errors. Runtime smoke testing on Cascade Lake Xeon hardware should confirm representative aliases from CAS, rank-specific CAS, queue occupancy, PMM bandwidth, and fixed clocktick families appear in `perf list` and are accepted by `perf stat -e`.
