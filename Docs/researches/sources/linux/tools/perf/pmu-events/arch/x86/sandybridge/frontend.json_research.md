# Research: sources/linux/tools/perf/pmu-events/arch/x86/sandybridge/frontend.json

## Purpose

This file defines Sandy Bridge front-end performance events. Its 33 records describe branch resteers, decoded-stream-buffer to MITE switches, decoded-stream-buffer fill cancellations, instruction-cache behavior, IDQ delivery paths, microcode sequencer delivery, uops not delivered, and instruction queue writes.

## Important APIs and Data Structures

The file uses the common core event object schema: `EventName`, `EventCode`, `UMask`, `BriefDescription`, `SampleAfterValue`, and `Counter`. Several records add `CounterMask`, `Invert`, or `EdgeDetect` to express cycle-threshold or transition semantics. `PublicDescription` appears on selected events where short descriptions are not enough for user-facing documentation.

Important event families include `BACLEARS`, `DSB2MITE_SWITCHES`, `DSB_FILL`, `ICACHE`, `IDQ`, `IDQ_UOPS_NOT_DELIVERED`, and `INSTS_WRITTEN_TO_IQ`.

## Control Flow

There is no executable flow. The declarative flow is from raw front-end event selector metadata to perf aliases, then into derived metrics. For example, the `DSB2MITE_SWITCHES.PENALTY_CYCLES` and `IDQ_UOPS_NOT_DELIVERED.*` aliases feed front-end latency and bandwidth formulas in `snb-metrics.json`.

## Dependencies

The file depends on Sandy Bridge core counter capacity from `counter.json`. It integrates with `pipeline.json` for branch misprediction, cycle, and uop-slot context, and with `snb-metrics.json` for top-down metrics such as `tma_frontend_bound`, `tma_fetch_bandwidth`, `tma_fetch_latency`, `tma_branch_resteers`, `tma_dsb_switches`, and instruction-cache related issue groups.

## Integration Points

The event names are direct perf aliases and metric inputs. They are grouped conceptually by `metricgroups.json` entries such as `Frontend`, `FetchBW`, `FetchLat`, `DSB`, `DSBmiss`, `IcMiss`, and top-down levels. The file is a primary source for diagnosing under-delivery of uops from the front end.

## Risks

Events with `CounterMask`, `Invert`, and `EdgeDetect` are more fragile than simple occurrence counters because a schema or parser mistake can invert the meaning from event count to cycle condition. Front-end metric formulas depend on exact event naming and on compatible count domains; renaming or changing `IDQ_UOPS_NOT_DELIVERED` aliases can break top-down expressions.

## Test and Build Signals

The file should parse as a JSON array of 33 objects. Validation should check that threshold modifiers are retained in generated event metadata, that all event names referenced by `snb-metrics.json` resolve, and that front-end metric groups listed in `metricgroups.json` correspond to actual `MetricGroup` values in `snb-metrics.json`.
