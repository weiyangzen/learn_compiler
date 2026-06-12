# Research: sources/linux/tools/perf/pmu-events/arch/x86/graniterapids/frontend.json

## Purpose

This JSON file defines Granite Rapids front-end PMU events for Linux `perf`. It is declarative metadata, not executable code: each array element names a hardware event, encodes its event selector fields, and provides descriptions and sampling defaults used when perf exposes model-specific event aliases for the Granite Rapids x86 PMU.

The file focuses on instruction fetch and decode behavior: branch address clears, length-changing-prefix stalls, microcode sequencer activity, DSB-to-MITE switches, retired front-end latency categories, instruction-cache stalls, IDQ delivery, and cycles or uops delivered by DSB, MITE, and MS paths.

## Important APIs/Data Structures

The top-level structure is an array of 46 event objects. Important fields are:

- `EventName`: the perf-visible symbolic event alias, such as `BACLEARS.ANY`, `FRONTEND_RETIRED.L1I_MISS`, `IDQ.DSB_UOPS`, and `IDQ_UOPS_NOT_DELIVERED.CORE`.
- `EventCode` and `UMask`: the hardware event select and unit-mask values that encode the event.
- `Counter`: the programmable counter set accepted by the event. Most entries use general counters `0,1,2,3`, while retired front-end events often allow `0,1,2,3,4,5,6,7`.
- `CounterMask`, `Invert`, and `EdgeDetect`: optional qualifier fields used by some cycle, threshold, and edge-style events.
- `MSRIndex` and `MSRValue`: extra model-specific register programming required by selected precise distribution or retired-latency events.
- `RetirementLatencyMin`, `RetirementLatencyMax`, and `RetirementLatencyMean`: latency bucket metadata for `FRONTEND_RETIRED.LATENCY_GE_*` aliases.
- `SampleAfterValue`: the default sampling period.
- `BriefDescription` and `PublicDescription`: short and expanded documentation surfaced to users.

The event families present are `BACLEARS`, `DECODE`, `DSB2MITE_SWITCHES`, `FRONTEND_RETIRED`, `ICACHE_DATA`, `ICACHE_TAG`, `IDQ`, `IDQ_BUBBLES`, and `IDQ_UOPS_NOT_DELIVERED`.

## Control Flow

There is no local control flow. The data is consumed by perf's PMU event-table generation and lookup path. Conceptually, build-time tooling validates and converts this JSON array into generated event tables; runtime perf commands then match user-facing aliases to these field values and program the PMU.

The consumer flow is:

1. Read Granite Rapids event JSON from the architecture PMU event directory.
2. Parse each event object and preserve its event selector, mask, counter, MSR, and description fields.
3. Include the generated aliases in perf's model-specific event database.
4. When users request an alias, program the relevant counter fields and optional MSRs.

## Dependencies

This file depends on perf's common PMU event JSON schema and on Granite Rapids hardware event semantics. It does not import other JSON files directly, but metrics in `gnr-metrics.json` may reference events from this file by `EventName`.

The data assumes support for Intel front-end concepts and PMU features including IDQ, DSB, MITE, microcode sequencer flows, instruction-cache tag/data stall events, and front-end retired latency classification.

## Integration Points

The primary integration point is the Linux perf PMU events database under `tools/perf/pmu-events/arch/x86/graniterapids`. This file provides low-level event aliases used by `perf stat`, `perf record`, and higher-level metric expressions.

It also integrates with Granite Rapids metrics through names such as `FRONTEND_RETIRED.*`, `IDQ.*`, `IDQ_BUBBLES.*`, and `IDQ_UOPS_NOT_DELIVERED.*`. Those aliases can feed Top-Down Microarchitecture Analysis metrics for front-end bound, fetch bandwidth, fetch latency, DSB, MITE, microcode sequencer, branch resteers, and instruction-cache miss categories.

## Risks

Incorrect `EventCode`, `UMask`, `CounterMask`, `Invert`, or `MSRValue` fields would silently produce wrong measurements while still parsing successfully. This is especially risky for the `FRONTEND_RETIRED` latency buckets and MSR-qualified events, where names are similar but threshold and MSR settings differ.

Counter availability is another risk. If `Counter` constraints are too broad or too narrow, perf may either schedule invalid combinations or reject valid ones. Sampling defaults also matter: overly low or high `SampleAfterValue` values can affect overhead and statistical usefulness.

Description drift is possible because the file documents hardware behavior in text. If descriptions no longer match the encoded event fields, users may choose the wrong event even though the JSON remains syntactically valid.

## Test/Build Signals

Useful validation signals are JSON parsing success, perf PMU event generation success, and no duplicate or malformed aliases for this Granite Rapids directory. `jq` successfully parses the file as an array with 46 entries.

Runtime signals include `perf list` showing the front-end aliases on a Granite Rapids-capable build and `perf stat -e <alias>` accepting representative events such as `IDQ.DSB_UOPS` and `FRONTEND_RETIRED.L1I_MISS` on matching hardware. Metric validation should also ensure expressions in `gnr-metrics.json` that reference these aliases resolve without missing-event errors.
