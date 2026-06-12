# Research: sources/linux/tools/perf/pmu-events/arch/x86/knightslanding/uncore-cache.json

## Purpose

This JSON file defines Intel Knights Landing uncore cache and CHA PMU events for perf's x86 event database. It gives named events for distributed cache/home-agent behavior, including TOR inserts and occupancy, mesh/ring traffic, ingress and egress queue pressure, credit acquisition and occupancy, snoop-filter lookup behavior, retry/reject paths, and cache-line victimization.

The file contains 421 event descriptors, all tagged with `Unit: CHA` and `PerPkg: 1`, so these events are package-scope uncore events rather than normal core PMU events.

## Important APIs/Data Structures

The file is a top-level JSON array of event descriptor objects. Important fields are `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `Unit`, and `PerPkg`. The `Counter` field usually allows CHA counters `0,1,2,3`; `EventCode` selects the base uncore event; `UMask` selects a subevent such as a ring direction, queue, credit type, or transgress number.

Major event families include:

- `UNC_C_TOR_INSERTS`, covering TOR insert classifications such as IPQ, IRQ, PRQ, hit, miss, and local request combinations.
- `UNC_H_AG0_*` and `UNC_H_AG1_*`, covering agent credit acquisition, credit occupancy, and stalls caused by missing horizontal egress credits.
- `UNC_H_EGRESS_*` and `UNC_H_INGRESS_*`, covering queue inserts, occupancy, full/not-empty cycles, bypasses, NACKs, starvation, and retries.
- `UNC_H_HORZ_RING_*`, `UNC_H_VERT_RING_*`, `UNC_H_RING_*`, and `UNC_H_RING_BOUNCES_*`, covering mesh/ring utilization and routing effects.
- `UNC_H_TOR_*`, `UNC_H_SF_LOOKUP`, `UNC_H_CACHE_LINES_VICTIMIZED`, and `UNC_H_MISC`, covering cache home-agent request tracking and cache/snoop metadata.
- `UNC_H_CLOCK` and `UNC_H_U_CLOCKTICKS`, providing clock-style reference events for uncore analysis.

## Control Flow

There is no executable control flow in the JSON itself. Perf's pmu-events build tooling parses the array, validates descriptor fields, and emits generated event tables for the Knights Landing CPU map. At runtime, `perf list` and `perf stat` resolve a selected `EventName` to the matching CHA `EventCode`, `UMask`, package scope, and allowed counter set.

Subevent naming supplies the practical control path: users choose a family and subevent suffix, perf maps that suffix to a mask, and the kernel programs a compatible uncore CHA counter. Events with `_EXT` suffixes extend transgress or credit selectors beyond the low mask range used by the base event families.

## Dependencies

The descriptors depend on perf's pmu-events JSON schema, Intel Knights Landing CHA uncore PMU hardware, and kernel support for the KNL uncore CHA PMU unit. They also depend on perf preserving `PerPkg: 1` so counts are interpreted as package-level uncore counts.

The meanings of TOR, CHA, CMS, ingress, egress, ring, snoop-filter, credit, and transgress subevents come from the Knights Landing uncore PMU specification. Metric files or user scripts may depend on the exact event names when composing derived cache, mesh, and queue-pressure metrics.

## Integration Points

This file integrates with the x86 `pmu-events` architecture map for Knights Landing. It feeds generated perf event lookup tables, `perf list` documentation, and event selection for `perf stat -e` or `perf record -e` on matching hardware.

The most important runtime integration point is the `CHA` unit tag. It routes the events to uncore CHA PMUs instead of core PMCs. The `PerPkg` tag tells perf users and tooling that the count is package-scoped, which affects aggregation across sockets and interpretation against core-local activity.

## Risks

The largest risk is silent miscounting from incorrect `UMask` values because many event families share a base `EventCode` and differ only by mask bits. Aggregate masks such as local-all or any-of-transgress selectors must remain consistent with their component subevents.

The file is large and repetitive, so copy/paste drift between agent 0 and agent 1, horizontal and vertical ring families, or base and `_EXT` variants would be hard to spot from JSON syntax alone. Another risk is scheduling a CHA event as a core event if `Unit` or `PerPkg` metadata is lost.

Descriptions use hardware-specific terms and some terse labels. That is acceptable for perf metadata, but users can misinterpret queue occupancy, credit acquisition, and stall events as directly additive when they often describe different phases of the same traffic path.

## Test/Build Signals

Useful validation signals include successful JSON parsing, successful perf pmu-events table generation, and `perf list` showing Knights Landing `UNC_C_*` and `UNC_H_*` CHA events. Representative `perf stat` runs on KNL hardware should accept events such as `UNC_C_TOR_INSERTS.LOC_ALL`, `UNC_H_TOR_OCCUPANCY.*`, and ring or ingress/egress events without PMU scheduling errors.

Additional checks should confirm that all 421 descriptors retain `Unit: CHA`, `PerPkg: 1`, valid counter lists, and nonempty event names and descriptions.
