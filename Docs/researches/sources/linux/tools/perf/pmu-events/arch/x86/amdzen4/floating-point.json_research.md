# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen4/floating-point.json

## Purpose

This file defines Zen 4 floating-point, vector, packed integer, and SSE/AVX operation PMU events for perf. It greatly expands operation classification compared with simpler FP tables by distinguishing retired operation type, width, packed operation form, packed integer operation type, and dispatch or serialization faults.

## Important APIs/Data Structures

The file is a JSON array of core PMU event descriptors with `EventName`, `EventCode`, `UMask`, and `BriefDescription`. Major families include `fp_ret_x87_fp_ops.*`, `fp_ret_sse_avx_ops.*`, `fp_ops_retired_by_type.*`, `fp_ops_retired_by_width.*`, `fp_pack_ops_retired.*`, `packed_int_op_type.*`, `sse_avx_ops_retired.*`, `fp_disp_faults.*`, and `fp_retired_ser_ops.*`.

## Control Flow

Perf's pmu-events generator reads the descriptors and emits aliases. Runtime collection is driven by perf selecting an alias and programming the core PMU event code and mask for the desired operation class.

## Dependencies

The descriptors depend on AMD Zen 4 FP/vector PMU encodings and perf's event schema. Recommended metrics may use the broad SSE/AVX counters for stall or throughput calculations, while users can manually select narrower operation-type events for detailed analysis.

## Integration Points

This file integrates with perf list and perf stat as the Zen 4 source of FP/vector event names. It complements core retirement events by breaking down what kind of vector or floating-point work retired.

## Risks

The file has many closely related subevents. Width, type, packed integer, and SSE/AVX families should not be treated as interchangeable. Some masks may describe overlapping categories, so summing arbitrary aliases can double count unless the hardware documentation defines them as partitions.

## Test/Build Signals

Signals include valid JSON, generated perf event tables, `perf list` visibility, and targeted runtime checks using x87, scalar FP, packed FP, packed integer, SSE, AVX, divide, multiply, and fused multiply-add workloads on Zen 4.
