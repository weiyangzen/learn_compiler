# Research: sources/linux/tools/perf/pmu-events/arch/x86/icelake/frontend.json

## Purpose

This file is an Ice Lake client PMU event table for front-end behavior in Linux `perf`. It defines 39 JSON event objects that describe branch resteers, length-changing-prefix decode stalls, DSB-to-MITE transitions, instruction-cache/tag/fill events, retired front-end miss qualifiers, and IDQ delivery/not-delivered counters. The file is data consumed by the perf PMU events generation path; it does not contain executable control flow.

## Important APIs/Data Structures

The top-level structure is a JSON array of event records. The stable record keys are `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `PublicDescription`, and `SampleAfterValue`. Some records add `CounterMask`, `EdgeDetect`, `Invert`, `MSRIndex`, and `MSRValue` to describe thresholded events, edge-detected transitions, inverted counting, and PEBS/front-end retirement MSR selectors.

Important event families include `BACLEARS.ANY`, `DECODE.LCP`, `DSB2MITE_SWITCHES.*`, `FRONTEND_RETIRED.*`, `ICACHE_16B.*`, `ICACHE_64B.*`, `IDQ.*`, and `IDQ_UOPS_NOT_DELIVERED.*`. `FRONTEND_RETIRED.*` entries share `EventCode` `0xc6`, `UMask` `0x1`, and `MSRIndex` `0x3F7`, with different `MSRValue` selectors for DSB, L1I, L2, iTLB, STLB, and latency-threshold attribution.

## Control Flow

At build or runtime table-generation time, perf's PMU event tooling can parse the array, validate each object, and expose each `EventName` as a named event. At measurement time, event selection flows from the user-visible name to the encoded `EventCode`, `UMask`, optional counter mask/edge/invert bits, and optional MSR selector values. The JSON itself is declarative; ordering is mainly useful for readability and deterministic generated output.

## Dependencies

The records depend on perf's shared PMU-event JSON schema and on Ice Lake architectural PMU encodings. They also depend on companion Ice Lake files for higher-level interpretation: formulas in `icl-metrics.json` reference front-end events and metric groups in `metricgroups.json` name groups such as `Frontend`, `FetchBW`, `FetchLat`, `DSB`, `DSBmiss`, `IcMiss`, `tma_frontend_bound_group`, `tma_fetch_latency_group`, and `tma_icache_misses_group`.

## Integration Points

This file integrates with `perf list`, `perf stat`, and generated PMU event lookup tables for the `arch/x86/icelake` model. Metric formulas can consume event names such as `IDQ_UOPS_NOT_DELIVERED.CORE`, `IDQ.MITE_UOPS`, `IDQ.MS_UOPS`, `DSB2MITE_SWITCHES.PENALTY_CYCLES`, and `FRONTEND_RETIRED.*` to build top-down front-end metrics. The `SampleAfterValue` values provide default sampling periods for `perf record` style workflows.

## Risks

Many events share event code/umask pairs and rely on extra fields such as `CounterMask`, `EdgeDetect`, `Invert`, `MSRIndex`, and `MSRValue`; dropping those fields would silently change semantics. The `FRONTEND_RETIRED.LATENCY_GE_*` family is especially selector-sensitive. Alias descriptions such as `DECODE.LCP` and `ICACHE_16B.IFDATA_STALL` imply compatibility names, so renaming or deduplicating them without understanding perf alias handling could break users. Counter constraints vary between general counters `0,1,2,3` and `0,1,2,3,4,5,6,7`, which affects schedulability.

## Test/Build Signals

`jq` parses the file successfully as a 39-entry array. Useful validation signals are JSON syntax checks, generated PMU table builds, `perf list` visibility for representative names, and `perf stat -e` smoke tests on Ice Lake hardware. Formula validation should include metrics that reference front-end event names to catch spelling or encoding drift.
