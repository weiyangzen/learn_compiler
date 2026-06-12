# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen1/floating-point.json

## Purpose
Defines 32 AMD Zen 1 floating-point events for FPU pipe assignment, FPU pipe assignment totals by pipe, floating-point scheduler empty state, retired SSE/AVX operations by operation class, and FP dispatch faults.

## Important APIs/data structures
The top-level structure is a JSON array with 32 entries. 32 entries define raw PMU aliases with `EventName`; representative names include `fpu_pipe_assignment.dual`, `fpu_pipe_assignment.dual3`, `fpu_pipe_assignment.dual2`, `fpu_pipe_assignment.dual1`, `fpu_pipe_assignment.dual0`, `fpu_pipe_assignment.total`, `fpu_pipe_assignment.total3`, `fpu_pipe_assignment.total2`. Observed fields are `BriefDescription`, `EventCode`, `EventName`, `PublicDescription`, `UMask`.

## Control flow
Perf treats the file as raw core PMU alias data. Runtime selection programs the encoded EventCode/UMask counters and reports counts for FP utilization and retired operations.

## Dependencies
Depends on Zen 1 FPU and FP retirement PMU encodings. The operation-class events are useful alongside core retired instruction counts for FLOP-style analysis.

## Integration points
Supports FP pipeline balance and retired SIMD operation analysis for Zen 1 workloads.

## Risks
Pipe-assignment events and retired-operation events answer different questions; using pipe assignment as FLOP count would be misleading. SSE/AVX classes require care around packed element widths.

## Test/build signals
JSON validation and alias generation are build signals. Runtime validation should use FP-heavy kernels with known SSE/AVX mixes and observe fp_ret_sse_avx_ops.* and fpu_pipe_assignment.*.
