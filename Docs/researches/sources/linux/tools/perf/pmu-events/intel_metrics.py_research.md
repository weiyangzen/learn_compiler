# Research: sources/linux/tools/perf/pmu-events/intel_metrics.py

## Purpose
`intel_metrics.py` generates Intel-specific perf metric JSON from the PMU event catalog. It builds low-power, branch, context-switch, floating-point, ILP, cache, memory, uncore, TSX, RAPL, SMI, and bandwidth metric groups for a selected x86 model.

## Important APIs and Data Structures
The public entry point is `main()`, with metric factories such as `Idle()`, `Rapl()`, `Smi()`, `Tsx()`, `IntelBr()`, `IntelCtxSw()`, `IntelFpu()`, `IntelIlp()`, `IntelL2()`, `IntelMissLat()`, `IntelMlp()`, `IntelPorts()`, `IntelSwpf()`, `IntelLdSt()`, `UncoreCState()`, `UncoreDir()`, `UncoreMem()`, `UncoreMemBw()`, `UncoreMemSat()`, and `UncoreUpiBw()`. It uses `Metric`, `MetricGroup`, `Event`, `MetricRef`, `Literal`, `Select`, `d_ratio`, `max`, `has_event`, and `source_count` from `metric.py`.

## Control Flow
`main()` validates the events directory, loads known events for the selected model, constructs a root `MetricGroup`, and prints either metric JSON or metric-group description JSON. Individual factory functions opportunistically create events inside `try` blocks and return `None` when a metric is unsupported by a model.

## Dependencies
It depends on `common_metrics.Cycles`, `metric.py`, model JSON under `events_path/x86/<model>/`, and runtime perf metric expression semantics such as `#smt_on`, `#num_cores`, and `duration_time`.

## Integration Points
Generated output feeds the PMU event JSON pipeline, which is later consumed by `jevents.py` to produce compact C tables for perf. Metric names and groups become user-facing `perf stat -M` entries.

## Risks
Broad `except` blocks intentionally hide unsupported events but can also hide malformed JSON or expression bugs. Some code mutates `Event.name` to append filters, so escaping and event validation are fragile. `UncoreMemBw()` references `args.model` instead of `_args.model`, which is a likely latent bug if that branch needs the model path.

## Test and Build Signals
Useful signals include running the generator for known x86 models, validating the resulting JSON through `jevents.py`, and checking `metric_test.py` for expression parser regressions.
