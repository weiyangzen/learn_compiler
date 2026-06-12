# Research: sources/linux/tools/perf/pmu-events/arch/x86/jaketown/frontend.json

## Purpose

This file defines JakeTown frontend PMU events for branch resteers, instruction cache behavior, decoded stream buffer activity, legacy MITE decode delivery, microcode sequencer delivery, and frontend under-delivery. These events support direct frontend analysis and topdown metrics that distinguish frontend latency from frontend bandwidth limits.

## Important APIs/data structures

The file is a JSON array of 33 event descriptors. Common fields include `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, and `BriefDescription`. Some entries use `PublicDescription`, `CounterMask`, `EdgeDetect`, and `Invert`.

Main event families are `BACLEARS`, `DSB2MITE_SWITCHES`, `DSB_FILL`, `ICACHE`, `IDQ`, `IDQ_UOPS_NOT_DELIVERED`, and `INSTS_WRITTEN_TO_IQ`. The `IDQ` family separates DSB, MITE, and microcode sequencer uop delivery and cycle residency. `IDQ_UOPS_NOT_DELIVERED` entries measure lost frontend delivery opportunities under different cycle qualifications.

## Control flow

The file has declarative control only. Perf parses the descriptors and maps selected event names to PMU programming. `CounterMask`, `EdgeDetect`, and `Invert` change hardware counting behavior for qualified cycles, occurrences, and inverted thresholds.

Frontend pipeline interpretation is encoded in event naming. For example, `DSB2MITE_SWITCHES.PENALTY_CYCLES` counts exposed cycles from switching out of the decoded uop cache path, while `IDQ.MS_SWITCHES` uses edge detection to count transitions to the microcode sequencer.

## Dependencies

The metadata depends on JakeTown core PMU encodings and perf's support for counter masks, edge detection, and inverted counter comparisons. It also depends on architectural frontend concepts such as the DSB decoded uop cache, MITE legacy decode pipeline, IDQ, RAT, branch prediction resteers, and microcode sequencer.

## Integration points

The events integrate with `perf list`, `perf stat`, and frontend-focused profiling. They are also used heavily by `jkt-metrics.json`: `IDQ_UOPS_NOT_DELIVERED.CORE` feeds `tma_frontend_bound`, `IDQ_UOPS_NOT_DELIVERED.CYCLES_0_UOPS_DELIV.CORE` feeds `tma_fetch_latency`, `DSB2MITE_SWITCHES.PENALTY_CYCLES` feeds `tma_dsb_switches`, `IDQ.DSB_UOPS`, `IDQ.MITE_UOPS`, and `IDQ.MS_UOPS` feed DSB coverage, and `IDQ.MS_SWITCHES` feeds microcode switch metrics.

## Risks

Many events are cycle-qualified rather than raw uop counts. Misreading a counter-mask event as a simple event count can distort frontend bottleneck analysis. `Invert` entries represent the complement of a threshold condition, so they require careful interpretation.

Frontend events often overlap: a microcode sequencer period may also affect IDQ delivery and topdown frontend categories. Derived metrics must account for overlap and avoid treating sibling metrics as mutually exclusive unless the metric definition explicitly makes them so.

## Test/build signals

Validation should confirm that the JSON parses to 33 entries and preserves optional fields including `CounterMask`, `EdgeDetect`, and `Invert`. Runtime signals include `perf list` exposing the frontend names and `perf stat` producing meaningful counts on instruction-cache, branchy, DSB-heavy, MITE-heavy, or microcoded-instruction workloads.
