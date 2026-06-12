# Research: sources/linux/tools/perf/pmu-events/arch/x86/skylakex/frontend.json

## Purpose

`frontend.json` is the SkylakeX core PMU event catalog for front-end delivery, fetch, decode, instruction-cache, decoded-stream-buffer, MITE, microcode-sequencer, and front-end starvation analysis. It gives `perf` the declarative aliases needed to expose these hardware events by name instead of requiring users or metric formulas to spell raw event encodings.

## Important APIs and Data Structures

The file is a JSON array of 49 event objects. Each object is an event definition keyed primarily by `EventName`, `EventCode`, `UMask`, and `Counter`, with optional metadata fields that refine scheduling and sampling:

- `BriefDescription` and `PublicDescription` provide user-facing text for `perf list` and documentation generation.
- `EventName` names aliases such as `BACLEARS.ANY`, `DSB2MITE_SWITCHES.COUNT`, `FRONTEND_RETIRED.LATENCY_GE_16`, `ICACHE_64B.IFTAG_MISS`, `IDQ.DSB_UOPS`, and `IDQ_UOPS_NOT_DELIVERED.CORE`.
- `EventCode` and `UMask` encode the raw programmable PMU selector.
- `Counter` constrains events to programmable counters `0,1,2,3` in this file.
- `CounterMask`, `EdgeDetect`, and `Invert` turn selected raw events into cycle-threshold, edge, or inverted-threshold forms. Examples include `IDQ.ALL_DSB_CYCLES_4_UOPS`, `IDQ.MS_SWITCHES`, and `IDQ_UOPS_NOT_DELIVERED.CYCLES_FE_WAS_OK`.
- `MSRIndex` and `MSRValue` configure special PEBS front-end retirement qualification. All 19 `FRONTEND_RETIRED.*` records use `MSRIndex` `0x3F7`.
- `PEBS` marks precise events; the 19 `FRONTEND_RETIRED.*` events are PEBS-capable.
- `SampleAfterValue` supplies default sampling periods.

## Control Flow

There is no runtime control flow in the JSON itself. The intended flow is declarative:

1. The perf PMU event tooling parses the SkylakeX event files for the selected CPU model.
2. Each object becomes a named event alias with raw event fields, optional counter modifiers, optional PEBS support, and default sampling period.
3. User commands or metric expressions select aliases such as `IDQ.MITE_UOPS` or `FRONTEND_RETIRED.ITLB_MISS`.
4. Perf programs the PMU using the event code, unit mask, counter mask/edge/invert modifiers, and, for front-end retired events, the front-end PEBS MSR value.
5. Counts or samples feed direct `perf stat`, `perf record`, and top-down front-end analyses.

The event groups separate naturally by prefix: branch resteers (`BACLEARS`), length-changing-prefix decode stalls (`DECODE`), DSB-to-MITE switching, PEBS-qualified front-end retirement latency/miss attribution, instruction-cache tag/data activity, IDQ source cycles/uops, and IDQ under-delivery.

## Dependencies

The definitions depend on SkylakeX PMU semantics: the raw event codes, unit masks, PEBS MSR `0x3F7`, and the availability of programmable counters 0 through 3. They also depend on perf's pmu-events JSON schema recognizing fields such as `CounterMask`, `EdgeDetect`, `Invert`, `MSRIndex`, `MSRValue`, and `PEBS`.

Metric files for SkylakeX can depend on these event aliases when computing top-down categories such as front-end bound, fetch latency, fetch bandwidth, DSB misses, MITE use, and instruction-cache misses. The file itself does not name metric groups, but its event names match categories represented in the SkylakeX metric group taxonomy.

## Integration Points

`frontend.json` integrates with the x86 SkylakeX pmu-events directory as one topic-specific event table. It is consumed alongside adjacent event files and metric definitions to populate generated perf event maps. User-visible integration points are `perf list` aliases, event encoding in `perf stat -e`, precise sampling for `FRONTEND_RETIRED.*`, and metric formulas that use IDQ, DSB, MITE, ICACHE, and front-end retired events.

The most important cross-file integration is with metrics that interpret under-delivered uops, front-end latency thresholds, DSB misses, iTLB misses, and MITE/DSB source cycles as top-down front-end symptoms.

## Risks

Wrong `MSRValue` entries for `FRONTEND_RETIRED.*` would silently attribute samples to the wrong front-end latency or miss condition. Counter-mask and invert mistakes can turn cycle-threshold events into different predicates, especially for IDQ cycle events. Aliases such as `DECODE.LCP` are documented as aliases to other event names, so duplicate semantic coverage must remain intentional. Public descriptions include microarchitecture-specific caveats, and using these aliases on a non-SkylakeX model would produce misleading results if model selection failed.

## Test and Build Signals

Useful validation signals are that the file remains valid JSON, contains 49 event objects, and every event has a stable `EventName` plus enough encoding data for perf to build an alias. `jq empty sources/linux/tools/perf/pmu-events/arch/x86/skylakex/frontend.json` should succeed. Perf event generation should preserve the 19 PEBS/MSR-qualified `FRONTEND_RETIRED.*` aliases and expose IDQ, ICACHE, DSB2MITE, BACLEARS, and decode aliases through `perf list` for SkylakeX.
