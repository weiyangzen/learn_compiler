# Research: sources/linux/tools/perf/pmu-events/arch/x86/sandybridge/snb-metrics.json

## Purpose

This file defines Sandy Bridge derived perf metrics. It contains 69 metric records for power residency, SMI visibility, uncore frequency, top-down microarchitecture analysis, floating-point mix, memory hierarchy pressure, front-end behavior, branch speculation, retirement, pipeline utilization, and system-level information.

## Important APIs and Data Structures

Each metric object is keyed by `MetricName` and includes `MetricExpr`, `MetricGroup`, and `BriefDescription`. Many records also include `PublicDescription`, `MetricThreshold`, `MetricConstraint`, `MetricgroupNoGroup`, and `ScaleUnit`.

`MetricExpr` is the most important field. It references event aliases from the other Sandy Bridge JSON files, built-in counters such as `duration_time`, MSR aliases such as `msr@tsc@`, `msr@aperf@`, and `msr@smi@`, cstate aliases such as `cstate_pkg@c2\-residency@`, and environment-like variables such as `#SMT_on`, `#num_dies`, `#num_cores`, and `#num_threads`.

## Control Flow

The metric file is declarative but expression evaluation creates a dependency graph. Leaf metrics such as package C-state residency and SMI count read direct counters. Informational metrics such as `tma_info_thread_slots` establish denominators. Top-down metrics then build progressively: L1 categories such as `tma_frontend_bound`, `tma_bad_speculation`, `tma_retiring`, and `tma_backend_bound` feed lower-level categories such as memory/core bound, branch mispredicts, fetch latency, FP arithmetic, and store bound.

## Dependencies

This file depends on event names from all listed event files: cache/offcore events, front-end delivery events, pipeline cycles/uops/branch events, floating-point events, virtual-memory/TLB events, memory latency events, and miscellaneous OS/SMI-related counters. It also depends on `metricgroups.json` for descriptions of its semicolon-separated `MetricGroup` tokens and on `counter.json` indirectly through event schedulability.

## Integration Points

The metrics are the main user-facing analysis layer above raw events. They integrate with perf metric selection by `MetricName`, group selection by `MetricGroup`, threshold-based highlighting through `MetricThreshold`, and grouping documentation through `metricgroups.json`. The file is also the convergence point where all listed raw-event files become a coherent Sandy Bridge profiling model.

## Risks

The highest risk is unresolved or renamed event aliases: one missing raw event can invalidate a metric expression or an entire top-down branch. Another risk is expression-domain mismatch; some formulas combine slots, cycles, uops, and percentages, so denominator metrics and `ScaleUnit` must remain consistent. Conditional expressions using `#SMT_on` and constraints such as `NO_GROUP_EVENTS` or `NO_GROUP_EVENTS_SMT` must be honored by consumers to avoid misleading values.

## Test and Build Signals

The file should parse as a JSON array of 69 metric objects. Validation should parse every `MetricExpr`, resolve every referenced event or metric name against the listed Sandy Bridge metadata, verify all `MetricGroup` tokens against `metricgroups.json` where applicable, and check that threshold expressions reference defined metrics. Successful metric table generation is a stronger signal than JSON syntax alone because expression references are cross-file contracts.
