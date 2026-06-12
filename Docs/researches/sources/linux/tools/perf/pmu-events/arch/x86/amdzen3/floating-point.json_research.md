# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen3/floating-point.json

## Purpose

This file defines Zen 3 floating-point and vector execution PMU events for perf. It covers FPU pipe assignment, retired SSE/AVX operations by operation type, floating-point dispatch faults, move elimination, and serialized floating-point operation classes.

## Important APIs/Data Structures

The file is a JSON array of core PMU event descriptors with fields such as `EventName`, `EventCode`, `UMask`, `BriefDescription`, and sometimes `PublicDescription`. Major families are `fpu_pipe_assignment.*`, `fp_ret_sse_avx_ops.*`, `fp_disp_faults.*`, `fp_num_mov_elim_scal_op.*`, and `fp_retired_ser_ops.*`.

## Control Flow

Perf consumes this declarative data during pmu-events generation. Event names become aliases that perf can resolve to raw event encodings. Runtime flow is driven by user selection: perf programs the selected event code and unit mask, then reports counts for matching floating-point pipeline activity.

## Dependencies

The file depends on AMD Zen 3 FPU PMU definitions and perf's JSON schema. Some events are likely to be referenced by higher-level metrics, such as SSE/AVX stall or floating-point throughput analysis, although the JSON itself does not define formulas.

## Integration Points

These events integrate with perf list, perf stat, and any derived metrics that need floating-point retired operation counts or pipe pressure. They complement core retirement events by identifying the type of work retired or blocked in the FP/vector subsystem.

## Risks

Several events are subevents under one event code, so the `UMask` mapping is critical. Operation families distinguish retired FLOPs, serialized operations, faults, and move elimination, and mixing these categories can distort floating-point performance conclusions. Descriptions also encode AMD-specific counting semantics that may not match architectural instruction counts.

## Test/Build Signals

Signals include successful JSON validation, generated event table output, visibility in `perf list`, and runtime counters that respond to scalar, SSE, AVX, divide, multiply-add, and serialized floating-point microbenchmarks on Zen 3 hardware.
