# Research: sources/linux/tools/perf/pmu-events/arch/x86/sierraforest/pipeline.json

## Purpose

This file defines Sierra Forest core pipeline PMU events for Linux `perf`. It contains 76 events covering branch retirement and misprediction, unhalted clocks, retired instructions and uops, load blocking, machine clears, serialization, top-down frontend/backend/bad-speculation/retiring categories, and selected arithmetic or miscellaneous retired activity.

## Important APIs/data structures

The top-level structure is an event-object array. Important fields include `EventName`, `EventCode`, `UMask`, `Counter`, `CounterMask`, `SampleAfterValue`, `BriefDescription`, `PublicDescription`, `Deprecated`, and `Errata`. Major families include `BR_INST_RETIRED`, `BR_MISP_RETIRED`, `CPU_CLK_UNHALTED`, `INST_RETIRED`, `LD_BLOCKS`, `MACHINE_CLEARS`, `TOPDOWN_*`, `UOPS_ISSUED`, and `UOPS_RETIRED`.

## Control flow

The file is declarative. Build-time pmu-events tooling parses it and emits Sierra Forest event metadata. Runtime control starts when users select a symbolic pipeline event; perf resolves that name to a PMU event code, unit mask, optional counter mask, and sampling period, then asks the kernel to program the core PMU.

## Dependencies

The table depends on Sierra Forest core PMU encodings, top-down analysis event definitions, and perf's event JSON schema. It shares core counters with cache, memory, frontend, and FP event files. Entries marked with `Errata` depend on model-specific caveats, and deprecated entries depend on perf preserving compatibility while steering users away from older names.

## Integration points

This is one of the central Sierra Forest event files for `perf stat`, `perf record`, and top-down microarchitecture analysis. It integrates with metric definitions that compute CPI, branch-miss rates, retiring fractions, bad-speculation fractions, backend-bound categories, and frontend-bound categories. Clock and instruction events here often serve as denominators for metrics built from other files.

## Risks

Three entries are marked `Deprecated`, and at least some entries carry errata annotations, so consumers should preserve metadata and avoid blindly treating every event as equally reliable. Top-down events count slots or pipeline categories rather than ordinary occurrences; mixing them with operation counts can produce invalid formulas. Counter pressure is likely because these events are commonly combined with cache and memory events.

## Test/build signals

Build signals are valid JSON and successful generated table creation. Runtime signals include `perf list` visibility for branch, clock, instruction, uop, and top-down event names on Sierra Forest. Representative smoke tests should count `CPU_CLK_UNHALTED.THREAD`, `INST_RETIRED.ANY`, a branch event, and several `TOPDOWN_*` events, confirming deprecated and errata metadata remains visible where expected.
