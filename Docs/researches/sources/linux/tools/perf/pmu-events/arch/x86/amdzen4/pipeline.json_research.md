# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen4/pipeline.json

## Purpose

This file defines Zen 4 pipeline metrics for perf. It models dispatch-slot utilization and high-level bottleneck categories: frontend bound, bad speculation, backend bound, SMT contention, retiring, and level-2 breakdowns for frontend latency/bandwidth, bad-speculation causes, backend memory versus CPU, and retiring fastpath versus microcode.

## Important APIs/Data Structures

The JSON array contains metric descriptors rather than raw event descriptors. Fields include `MetricName`, `BriefDescription`, `MetricExpr`, `MetricGroup`, and `ScaleUnit`. Key metrics include `total_dispatch_slots`, `frontend_bound`, `bad_speculation`, `backend_bound`, `smt_contention`, `retiring`, `frontend_bound_latency`, `bad_speculation_mispredicts`, `backend_bound_memory`, and `retiring_microcode`.

## Control Flow

Perf's metric parser reads each `MetricExpr`, resolves referenced events or earlier metrics, collects the required counters, and evaluates formulas such as `d_ratio(...)`, arithmetic expressions, and constrained raw event syntax like `cpu@event,cmask=...@`.

## Dependencies

The metrics depend on Zen 4 core and other event aliases, including `ls_not_halted_cyc`, `de_no_dispatch_per_slot.*`, `de_src_op_disp.all`, `ex_ret_ops`, `ex_ret_brn_misp`, `resyncs_or_nc_redirects`, `ex_no_retire.*`, and microcode retirement events.

## Integration Points

This file integrates multiple raw PMU event files into a user-facing pipeline analysis view. It gives perf users grouped `PipelineL1` and `PipelineL2` metrics that summarize execution bottlenecks without manually composing low-level event formulas.

## Risks

Metric formulas are sensitive to event availability and naming. Derived metrics reference other metrics, so dependency order and expression resolution matter. Dispatch-slot formulas assume six dispatch slots per cycle; applying the file outside Zen 4 would produce wrong conclusions.

## Test/Build Signals

Signals include JSON validation, successful metric generation, `perf list --metrics` showing `PipelineL1` and `PipelineL2` groups, and `perf stat -M frontend_bound,backend_bound,retiring` evaluating without unresolved events on Zen 4 hardware.
