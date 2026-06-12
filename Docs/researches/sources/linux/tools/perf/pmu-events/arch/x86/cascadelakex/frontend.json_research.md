# Research: sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/frontend.json

## Purpose

`frontend.json` defines Cascade Lake Xeon perf event aliases for instruction-fetch and front-end delivery behavior. It covers branch resteers, length-changing-prefix decode stalls, Decode Stream Buffer to MITE switches, frontend-retired latency and miss classes, instruction-cache/tag events, IDQ delivery source counts, microcode sequencer activity, and uops-not-delivered signals.

The file is PMU metadata for perf. It does not implement front-end logic; it gives perf named access to hardware events used by direct event collection and by higher-level frontend/top-down metrics.

## Important APIs/Data Structures

The top-level structure is a flat JSON array with 49 event objects. Important fields include:

- `EventName`: user-visible alias, such as `BACLEARS.ANY`, `DECODE.LCP`, `DSB2MITE_SWITCHES.COUNT`, `FRONTEND_RETIRED.DSB_MISS`, `FRONTEND_RETIRED.ITLB_MISS`, `ICACHE_64B.IFTAG_MISS`, `IDQ.DSB_UOPS`, `IDQ.MITE_UOPS`, `IDQ.MS_UOPS`, and `IDQ_UOPS_NOT_DELIVERED.CORE`.
- `EventCode`: hardware event select. Major families in this file include `0xC6`/`0xc6` for `FRONTEND_RETIRED.*`, `0x79` for IDQ source and uop-delivery events, `0x83` and `0x80` for instruction-cache/tag events, `0x9C` for IDQ uops-not-delivered variants, `0xAB` for DSB-to-MITE switch events, `0x87` for LCP decode stalls, and `0xE6` for branch-address clears.
- `UMask`: subevent mask for each event family.
- `Counter`: supported generic counters, generally `0,1,2,3`.
- `MSRIndex` and `MSRValue`: used by many `FRONTEND_RETIRED.*` PEBS events to select a precise frontend-retired latency or miss class through MSR programming.
- `PEBS`: marks events that support precise event-based sampling.
- `CounterMask`, `Invert`, and `EdgeDetect`: optional qualifiers for cycle-threshold, inverted, or edge-counting semantics.
- `SampleAfterValue`, `BriefDescription`, and `PublicDescription`: sampling and help metadata.

The 49 aliases include 18 uppercase `0xC6` `FRONTEND_RETIRED.*` records plus one lowercase `0xc6` spelling, 15 `0x79` IDQ-family records, 6 `0x9C` uops-not-delivered records, 4 `0x83` instruction-cache/tag records, and small branch/decode/switch families.

## Control Flow

There is no executable control flow in the file. The effective flow is:

1. Perf's pmu-events generator parses the JSON records for the Cascade Lake Xeon model.
2. Each record becomes an event alias with event select, mask, counter, PEBS, MSR, and display metadata.
3. At runtime, perf maps a selected alias to core PMU programming. For `FRONTEND_RETIRED.*` aliases, perf must also apply the listed MSR index/value selector.
4. Higher-level metrics in `clx-metrics.json` use these aliases to compute frontend-bound, fetch-latency, fetch-bandwidth, DSB, MITE, microcode-sequencer, iTLB, and instruction-cache breakdowns.

The frontend-retired aliases represent repeated variants of one base hardware event selected by different `MSRValue` values. IDQ and cache aliases are repeated variants selected mostly by `UMask` and optional counter qualifiers.

## Dependencies

- Perf's x86 core PMU event parser, generator, and runtime event programming.
- PEBS support for precise `FRONTEND_RETIRED.*` events where `PEBS` is present.
- MSR programming support for `MSRIndex` `0x3F7` selectors used by frontend-retired events.
- Cascade Lake Xeon PMU semantics for DSB, MITE, IDQ, branch prediction unit, instruction-cache/tag behavior, and top-down slot accounting.
- The raw aliases are consumed by derived metrics in `clx-metrics.json`, so the event names are cross-file dependencies.

## Integration Points

This file is a key input to frontend-related Top-Down Microarchitecture Analysis metrics. Metrics such as `tma_frontend_bound`, `tma_fetch_latency`, `tma_fetch_bandwidth`, `tma_dsb`, `tma_mite`, `tma_dsb_switches`, `tma_lcp`, `tma_branch_resteers`, `tma_itlb_misses`, `tma_icache_misses`, and related `tma_info_frontend_*` values depend on events defined here.

Direct perf users also rely on these aliases for targeted investigation, for example sampling `FRONTEND_RETIRED.LATENCY_GE_16` or counting `IDQ.MITE_UOPS` versus `IDQ.DSB_UOPS` to distinguish legacy decode and decoded-uop-cache delivery.

## Risks

- `FRONTEND_RETIRED.*` events require exact `MSRValue` selectors. A transcription error can turn one latency threshold or miss class into another while leaving the base event valid.
- The file contains both `0xC6` and `0xc6` event-code spellings. Hex case should be parser-equivalent, but normalization-sensitive tooling could treat them differently.
- PEBS level values vary between entries. Misinterpreting `PEBS` metadata can affect sampling precision expectations.
- IDQ, DSB, MITE, and uops-not-delivered events have overlapping meanings. Metrics must combine them with the intended slot/cycle normalization to avoid misleading frontend-bound attribution.
- Optional qualifiers such as `CounterMask`, `Invert`, and `EdgeDetect` change semantics beyond event code and mask alone.

## Test/Build Signals

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/cascadelakex/frontend.json` should report 49 entries.
- The observed key set is `BriefDescription`, `Counter`, `CounterMask`, `EdgeDetect`, `EventCode`, `EventName`, `Invert`, `MSRIndex`, `MSRValue`, `PEBS`, `PublicDescription`, `SampleAfterValue`, and `UMask`.
- Event-code distribution includes 15 records using `0x79`, 6 using `0x9C`, 4 using `0x83`, 2 using `0xAB`, and the frontend-retired family using `0xC6`/`0xc6`.
- Perf pmu-events generation should preserve PEBS and MSR selector metadata for `FRONTEND_RETIRED.*` aliases.
- Runtime smoke tests on Cascade Lake Xeon hardware should verify that representative events such as `BACLEARS.ANY`, `FRONTEND_RETIRED.DSB_MISS`, `IDQ.DSB_UOPS`, `IDQ.MITE_UOPS`, and `IDQ_UOPS_NOT_DELIVERED.CORE` appear in `perf list` and resolve in `perf stat` or `perf record` as appropriate.
