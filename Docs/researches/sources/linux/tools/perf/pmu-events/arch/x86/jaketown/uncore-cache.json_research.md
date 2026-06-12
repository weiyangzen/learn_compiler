# Research: sources/linux/tools/perf/pmu-events/arch/x86/jaketown/uncore-cache.json

## Purpose

This file defines Jaketown uncore cache, ring, home-agent, and memory-controller-adjacent PMU events for perf. It contains 205 event records with `UNC_C_*` CBOX events and `UNC_H_*` home-agent events. The events describe LLC lookups and victims, CBOX queues and rings, TOR inserts/occupancy, home-agent directory and request behavior, TAD regions, QPI/ring traffic, and read/write queue credit pressure.

The file is declarative metadata. It lets perf expose package-level uncore event aliases with the correct unit, counter, and unit-mask data.

## Important APIs/data structures

The top-level structure is a JSON array of event objects. Important fields include:

- `EventName`: uncore event alias, generally prefixed with `UNC_C_` for CBOX/cache-box events or `UNC_H_` for home-agent events.
- `Unit`: uncore PMU unit name. The file uses `CBOX` for CBOX records and `HA` for `UNC_H_*` home-agent records.
- `PerPkg`: set to `1`, indicating package-level counting semantics.
- `EventCode` and `UMask`: uncore PMU selector and unit-mask data. Some clock or fixed-style entries omit these fields.
- `Counter`: legal uncore counter set, which varies by event family. For example, some occupancy and ring events require counters other than the general set.
- `BriefDescription` and `PublicDescription`: event explanations, including important filter notes for LLC lookup and ring-direction events.

Major CBOX families include `UNC_C_LLC_LOOKUP`, `UNC_C_LLC_VICTIMS`, `UNC_C_RING_*`, `UNC_C_RxR_*`, `UNC_C_TOR_INSERTS`, `UNC_C_TOR_OCCUPANCY`, and `UNC_C_TxR_*`. Major home-agent families include `UNC_H_DIRECTORY_*`, `UNC_H_IMC_WRITES`, `UNC_H_REQUESTS`, `UNC_H_RING_*`, `UNC_H_TAD_REQUESTS_*`, `UNC_H_TxR_*`, `UNC_H_RPQ_*`, and `UNC_H_WPQ_*`.

## Control flow

There is no imperative control flow in this file. The data-driven flow is:

1. Perf's PMU event tooling parses the array.
2. Each object is emitted as an uncore event alias tied to its `Unit` and package-level scope.
3. When selected, perf programs the matching uncore PMU unit and counter using the event code, unit mask, and allowed counter information.
4. Events with filtering requirements rely on the user or tooling to provide the relevant uncore filter configuration.

## Dependencies

The file depends on perf's uncore PMU event schema and on Jaketown uncore unit naming, especially the `CBOX` and `HA` unit identifiers. It also depends on correct handling of `PerPkg`, `Unit`, and family-specific counter constraints. The LLC lookup descriptions explicitly mention non-standard filtering requirements and CBo global-control state bits, so correct measurement may require filter configuration beyond the JSON fields shown here.

The ring events depend on Jaketown topology terminology: clockwise/counter-clockwise or up/down ring directions, even/odd paths, and left/right placement of CBOX stops. These terms are part of the hardware contract represented by the event descriptions.

## Integration points

This file integrates with memory, cache, server, and SoC-oriented analysis. It complements `memory.json` by showing where offcore responses may originate or bottleneck in the uncore fabric. It also supports package-level analysis that core-only files cannot provide, such as ring utilization, CBOX TOR occupancy, home-agent directory activity, TAD region requests, IMC writes, and queue credit starvation.

The metric group map contains likely presentation categories such as `CacheHits`, `CacheMisses`, `Mem`, `MemoryBW`, `Offcore`, `Server`, `Snoop`, and `SoC`.

## Risks

The most important risk is assuming uncore aliases behave like ordinary core events. These entries are package-scoped and tied to named uncore units, not per-thread core PMU counters. Ignoring `Unit`, `PerPkg`, or counter restrictions can lead to failed event scheduling or misleading counts.

Another risk is filter-sensitive events. `UNC_C_LLC_LOOKUP.*` descriptions state that filter mask bit 0 and a cache state selection are required or the event counts nothing. Ring direction events also have topology-dependent meaning, so names such as `UP_EVEN` and `DOWN_ODD` cannot be interpreted without Jaketown ring placement context.

The file contains many related queue and ring aliases that differ only by channel, scheduler, direction, or request type. Bulk edits are prone to off-by-one region, channel, or umask mistakes.

## Test/build signals

The file parses as valid JSON with `jq empty` and contains 205 event records. Useful validation signals include successful perf PMU event table generation, recognition of both CBOX and home-agent uncore units, preservation of `PerPkg`, and spot checks that representative aliases such as `UNC_C_LLC_LOOKUP.DATA_READ`, `UNC_C_TOR_OCCUPANCY.ALL`, `UNC_H_IMC_WRITES.ALL`, and `UNC_H_TAD_REQUESTS_G0.REGION0` are visible to perf.
