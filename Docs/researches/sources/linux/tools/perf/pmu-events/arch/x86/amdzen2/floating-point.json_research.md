# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen2/floating-point.json

## Purpose
Defines 22 AMD Zen 2 floating-point events for FPU pipe assignment totals and per-pipe counts, retired SSE/AVX operation classes, floating-point dispatch faults, and FP scheduler empty state.

## Important APIs/data structures
The top-level structure is a JSON array with 22 entries. 22 entries define raw PMU aliases with `EventName`; representative names include `fpu_pipe_assignment.total`, `fpu_pipe_assignment.total3`, `fpu_pipe_assignment.total2`, `fpu_pipe_assignment.total1`, `fpu_pipe_assignment.total0`, `fp_ret_sse_avx_ops.all`, `fp_ret_sse_avx_ops.mac_flops`, `fp_ret_sse_avx_ops.div_flops`. Observed fields are `BriefDescription`, `EventCode`, `EventName`, `PublicDescription`, `UMask`.

## Control flow
Perf imports the objects as raw core PMU aliases. Runtime use programs EventCode/UMask counters for FP pipeline and retired SIMD activity.

## Dependencies
Depends on Zen 2 FPU PMU encodings. Compared with Zen 1, the set is smaller but keeps the major pipe-assignment and fp_ret_sse_avx_ops categories.

## Integration points
Supports FP throughput, SIMD mix, and FP scheduler diagnostics in perf stat/record workflows.

## Risks
Retired SSE/AVX operation classes are not automatically normalized by vector width or fused operation semantics. Pipe assignment measures utilization pressure, not retired numerical work.

## Test/build signals
Build checks are JSON parse and alias generation. Runtime validation should use FP division, multiply-add, and mixed SSE/AVX workloads to check fp_ret_sse_avx_ops.* and fpu_pipe_assignment.*.
