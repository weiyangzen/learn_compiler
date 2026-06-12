# Research: sources/linux/tools/perf/pmu-events/arch/x86/skylake/frontend.json

## Purpose

This file defines Skylake front-end PMU events for perf. It covers branch resteers, length-changing-prefix decode stalls, DSB-to-MITE switches, precise front-end retired latency events, instruction-cache/tag stalls, IDQ delivery source counts, microcode sequencer activity, and uops-not-delivered events.

## Important APIs/data structures

The file is a JSON array of 49 event records. Common fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, and descriptions. Some events add `CounterMask`, `EdgeDetect`, or `Invert` for threshold and cycle-selection behavior. The `FRONTEND_RETIRED.*` family uses `MSRIndex` `0x3F7`, per-event `MSRValue`, and `PEBS` metadata for precise front-end sampling.

Important families are `BACLEARS`, `DECODE`, `DSB2MITE_SWITCHES`, `FRONTEND_RETIRED`, `ICACHE_16B`, `ICACHE_64B`, `ICACHE_TAG`, `IDQ`, and `IDQ_UOPS_NOT_DELIVERED`.

## Control flow

The file is declarative. Perf resolves a front-end alias into a raw event selector, optional threshold qualifiers, and, for `FRONTEND_RETIRED.*`, an MSR-based filter before programming the PMU. Hardware then counts cycles, uops, switches, stalls, or retired instructions matching the selected condition.

## Dependencies

The definitions depend on Skylake front-end PMU semantics, including DSB, MITE, IDQ, instruction-cache tag/data behavior, and PEBS support for precise front-end-retired events. The MSR-filtered events depend on perf preserving the correct `MSRIndex`/`MSRValue` pairing.

## Integration points

These events feed perf aliases and front-end-focused top-down metrics. They integrate with `metricgroups.json` groups such as `Frontend`, `FetchBW`, `FetchLat`, `DSB`, `DSBmiss`, `IcMiss`, `LSD`, `MicroSeq`, `tma_fetch_bandwidth_group`, and `tma_fetch_latency_group`.

## Risks

The `FRONTEND_RETIRED.*` records are sensitive to MSR filter values; incorrect values can make aliases measure a different latency bucket or miss class. Some event descriptions distinguish true penalty cycles from routed uops or back-end stalls, so metric formulas must not treat all front-end cycle events as interchangeable. Alias overlap also matters: `DECODE.LCP` is documented as an alias of `ILD_STALL.LCP` in the pipeline file.

## Test/build signals

Validation should include JSON parsing, required-field checks, and perf table generation. A good static check is to ensure every `FRONTEND_RETIRED.*` event has `MSRIndex`, `MSRValue`, and `PEBS`. Runtime checks can use `perf list` and small workloads with instruction-cache pressure, DSB misses, and decode-prefix patterns to verify alias availability and plausible counter movement.
