# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/dc_fpu.c

## Purpose
This file manages kernel FPU protection for DC code paths that need floating-point operations. It wraps `kernel_fpu_begin/end` with recursion tracking, preemption control, assertions, and trace events.

## Important APIs/Data Structures
Public APIs are `dc_assert_fp_enabled`, `dc_is_fp_enabled`, `dc_fpu_begin`, and `dc_fpu_end`. The central data structure is per-CPU `fpu_recursion_depth`.

## Control Flow
`dc_fpu_begin` warns if not in task context, disables preemption, increments the per-CPU depth, and only calls `kernel_fpu_begin` for the outermost entry. `dc_fpu_end` decrements depth, calls `kernel_fpu_end` when leaving the outermost scope, warns on negative depth, traces the transition, and re-enables preemption. Assertion/query helpers read the current per-CPU depth.

## Dependencies
The file depends on Linux FPU APIs, per-CPU operations, preemption control, AMD `ASSERT`, and `TRACE_DCN_FPU` from DC tracing.

## Integration Points
Macros in `dc_fpu.h` call these functions for non-FPU compilation units. DCN code requiring floating-point math uses this API to bracket protected regions.

## Risks
Begin/end imbalance can leave preemption disabled, corrupt recursion depth, or misuse the kernel FPU. Calls outside task context are warned. Since depth is per-CPU and preemption is disabled after entry, the ordering is significant. Direct function calls bypassing macros lose call-site trace precision.

## Test/Build Signals
Runtime signals include `dcn_fpu` trace events with begin/end and recursion depth, warnings for non-task context or negative depth, and assertions from `dc_assert_fp_enabled`. Build signals include availability of Linux FPU APIs for the target architecture.
