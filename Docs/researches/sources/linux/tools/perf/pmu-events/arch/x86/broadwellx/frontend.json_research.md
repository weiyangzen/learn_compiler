# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwellx/frontend.json

## Purpose

This file defines BroadwellX front-end raw PMU events for perf. It is an array of 28 records covering branch-address clears, decode stream buffer to MITE switches, instruction cache hits/misses/stalls, IDQ delivery from DSB/MITE/MS/LSD paths, uops not delivered, and related front-end bandwidth or latency signals. These events support direct perf usage and top-down front-end metrics.

## Important APIs/data structures

Each record is a pmu-events descriptor with fields such as:

- `EventName`: named raw event, for example `BACLEARS.ANY`, `DSB2MITE_SWITCHES.PENALTY_CYCLES`, `ICACHE.MISSES`, `IDQ.ALL_DSB_CYCLES_4_UOPS`, or `IDQ_UOPS_NOT_DELIVERED.*`.
- `EventCode` and `UMask`: raw hardware encoding.
- `Counter`: allowed counters, usually `0,1,2,3`.
- `CounterMask`: present on many records to describe cycle delivery thresholds, such as any uop or four-uop delivery.
- `EdgeDetect` and `Invert`: optional edge/inversion qualifiers used by a small number of records.
- `SampleAfterValue`: default sampling period.
- `BriefDescription` and `PublicDescription`: event semantics for perf users.

## Control flow

There is no code flow in the JSON. perf uses the event descriptors to encode PMU events. The conceptual analysis flow is front-end source selection and delivery: instruction cache and branch redirection events indicate fetch/latency behavior; DSB, MITE, MS, and LSD events describe where uops are delivered from; `IDQ_UOPS_NOT_DELIVERED` events quantify under-delivery into the backend.

In metrics, these raw events flow into `tma_frontend_bound`, `tma_fetch_latency`, `tma_fetch_bandwidth`, DSB miss, branch resteer, and related top-down categories.

## Dependencies

The file depends on BroadwellX front-end PMU event definitions and on perf support for counter masks, edge detection, and invert flags. It is referenced by `bdx-metrics.json` through event names such as `BACLEARS.ANY`, `DSB2MITE_SWITCHES.PENALTY_CYCLES`, `ICACHE.IFDATA_STALL`, and `IDQ_UOPS_NOT_DELIVERED.CORE`.

## Integration points

The file is part of the BroadwellX perf PMU event table and integrates with top-down metric groups under front-end, fetch bandwidth, fetch latency, DSB/MITE/LSD, branch, and PGO-related groups. It is user-visible through perf event listing and stat/sampling commands, and it provides the raw count foundation for front-end-bound diagnosis.

## Risks

Counter-mask and invert/edge fields are easy to encode incorrectly because they change event meaning from raw occurrence counts to cycle-threshold or transition counts. Front-end events can be strongly affected by SMT, instruction cache state, branch prediction history, and microcode behavior; metrics that combine them may be workload-sensitive and difficult to validate from a single benchmark.

Renaming or removing records can break metric expressions. Another risk is descriptive ambiguity: similar IDQ events differ only by source path or delivery width, so user-facing descriptions must remain precise.

## Test/build signals

The file should parse as a JSON array with 28 event records. Static validation should check required fields and verify referenced names resolve from `bdx-metrics.json`. pmu-events table generation should succeed without schema or duplicate warnings. Runtime smoke tests can use `perf list` and measure representative instruction-cache, branch-heavy, and decode-heavy workloads with events such as `ICACHE.MISSES`, `BACLEARS.ANY`, and `IDQ_UOPS_NOT_DELIVERED.CORE`.
