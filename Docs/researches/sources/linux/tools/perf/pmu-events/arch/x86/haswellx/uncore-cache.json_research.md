# Research: sources/linux/tools/perf/pmu-events/arch/x86/haswellx/uncore-cache.json

## Purpose

`uncore-cache.json` is a declarative perf PMU event table for Haswell-EX/Haswell server uncore cache monitoring. It names the events that `perf` can expose for package-level CBOX and home-agent uncore units, including LLC misses and references, LLC lookups and victims, ring traffic, TOR/RxR/TxR queues, directory and snoop behavior, IMC-facing traffic, tracker occupancy, and credit pressure signals.

The file contains 398 JSON objects. Each object maps a user-visible event name to hardware programming fields and human-readable descriptions used by the perf PMU events machinery.

## Important APIs and Data Structures

The data structure is a top-level JSON array of event records. Common keys are:

- `EventName`: perf-visible symbolic name, usually grouped by a prefix such as `LLC_MISSES`, `UNC_C_LLC_LOOKUP`, `UNC_C_TOR_INSERTS`, `UNC_H_REQUESTS`, or `UNC_H_TRACKER_OCCUPANCY`.
- `EventCode` and `UMask`: hardware event selector fields. Most records have both, but clock-like and some fixed semantics omit one or both.
- `Unit`: target uncore PMU unit. This file has 180 `CBOX` records and 218 `HA` records.
- `Counter`: allowed hardware counters, commonly `0,1,2,3`, with a few events limited to `0`, `0,1`, or `0,1,2`.
- `PerPkg`: always `1`, indicating package-scoped interpretation rather than per-core counting.
- `Filter`: optional extra programming qualifiers such as `filter_opc`, `filter_nc`, `filter_tid`, `filter_state`, or related box-filter fields.
- `BriefDescription` and `PublicDescription`: concise and detailed user-facing explanations.
- `ScaleUnit`: optional unit annotation, often `64Bytes` for cache-line-sized traffic counts.

Important event families include LLC miss/reference aliases derived from `UNC_C_TOR_INSERTS`, CBOX lookup/victim/misc/LRU events, CBOX ring utilization and queue occupancy/starvation/retry events, HA directory lookup/update events, HITME lookup/hit state events, snoop response events, TAD request classes, IMC read/write events, and tracker occupancy/fullness events.

## Control Flow

There is no executable control flow in this source file. Runtime flow is data-driven:

1. The perf event-table generator or loader parses the JSON array for the Haswell-EX x86 PMU event directory.
2. A user requests a symbolic event name through perf tooling.
3. The perf PMU event layer matches `EventName`, picks the target `Unit`, and programs the PMU selector from `EventCode`, `UMask`, allowed `Counter`, package scope, and any `Filter` fields.
4. The uncore PMU driver applies those fields to the matching CBOX or HA hardware box.
5. Counter values are reported with descriptions and optional scale-unit metadata.

Several records are convenience aliases built from lower-level events. For example, `LLC_MISSES.*` entries use CBOX TOR insert miss opcodes, and `LLC_REFERENCES.*` entries use CBOX TOR insert opcode matches. The `UNC_C_LLC_LOOKUP.*` records use event `0x34` with state and transaction filters; the descriptions warn that state selection and umask bit 0 are required for meaningful counts.

## Dependencies

This JSON depends on the Linux perf PMU events schema accepted under `tools/perf/pmu-events`. It also depends on Haswell-EX uncore hardware definitions: CBOX counters, HA counters, event codes, unit masks, package scope, and MSR box-filter fields referenced by `Filter` and `PublicDescription`.

The semantic dependencies are the Intel uncore PMON event definitions for TOR, LLC lookup/victim, ring, HA directory, snoop, IMC, TAD, tracker, TxR/RxR, and credit events. The file is colocated with other Haswell-EX perf event catalogs such as core cache, memory, interconnect, IO, power, and metric JSON files.

## Integration Points

The primary integration point is perf's PMU event table pipeline. The file is consumed with the other architecture-specific JSON catalogs under `sources/linux/tools/perf/pmu-events/arch/x86/haswellx`, then surfaced to users through perf event listing, event selection, and metric tooling.

The event names are also integration contracts for scripts, dashboards, benchmark recipes, and metric expressions that refer to symbolic perf events. Records with `ScaleUnit: 64Bytes` can be integrated into bandwidth or traffic calculations by multiplying event counts by cache-line size. The CBOX and HA units connect this catalog to the Linux uncore PMU drivers that know how many boxes exist per package and how to program package-level counters.

## Risks

Incorrect `EventCode`, `UMask`, or `Filter` values can silently produce plausible but wrong performance data. This is especially risky for opcode-filtered TOR events, NID/TID filters, non-cacheable MMIO distinctions, and lookup events with nonstandard state-filter requirements.

Counter constraints matter: events limited to a subset of counters can fail scheduling or conflict with other events if the metadata is wrong. Missing `ScaleUnit` on traffic events can lead consumers to treat cache-line counts as raw events. Conversely, applying `64Bytes` to non-traffic occupancy or cycle events would produce misleading derived values.

Descriptions are part of the user interface. Stale or ambiguous descriptions can cause users to combine invalid subevents, misunderstand package-level aggregation, or compare CBOX ring directions incorrectly. The file also has event families with near-identical names and masks, so copy/paste mistakes are easy to miss in review.

## Test and Build Signals

Useful static signals include successful JSON parsing, every record having an `EventName`, expected schema keys only, unique event names within the file, valid hexadecimal `EventCode` and `UMask` strings where present, and recognized `Unit` names. For this file, a simple parse reports 398 records, 180 CBOX records, 218 HA records, and only the documented key set.

Build signals come from the perf PMU event generation path accepting the file with the rest of the Haswell-EX event catalogs. Runtime signals include `perf list` showing the Haswell-EX uncore cache events on compatible systems, symbolic event selection resolving to CBOX or HA PMUs, filtered events programming without parser errors, and sanity checks where clock, occupancy, LLC traffic, ring-use, and IMC-facing counters move under workloads that should exercise those paths.
