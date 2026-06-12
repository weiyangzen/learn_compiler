# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dc_trace.h

## Purpose

`dc_trace.h` defines tracepoint wrapper macros for display-core pipe state, DCE/DCN clock state, DCN FPU activity, and OPTC lock/unlock state.

## Important APIs/Data Structures

- `TRACE_DC_PIPE_STATE(pipe_ctx, max_pipes)` expands to `trace_dc_pipe_state()` when tracing is enabled.
- `TRACE_DCE_CLOCK_STATE(dce_clocks)` and `TRACE_DCN_CLOCK_STATE(dcn_clocks)` wrap clock-state tracepoints.
- `TRACE_DCN_FPU(begin, function, line, ref_count)` wraps FPU usage tracing.
- `TRACE_OPTC_LOCK_UNLOCK_STATE(optc, inst, lock)` wraps OPTC locking tracepoints.
- When `CREATE_TRACE_POINTS` is not defined, all macros compile to no-ops.

## Control Flow

The header uses conditional preprocessing. In tracepoint definition units, the macros invoke Linux tracepoints; in normal compilation, they disappear, avoiding runtime overhead and dependencies.

## Dependencies

When tracing is enabled, it includes `amdgpu_dm_trace.h`. Otherwise it has no runtime dependency beyond macro expansion.

## Integration Points

Display code can place trace macros in hot paths without directly depending on tracepoint definitions. This supports debugging mode programming, clock changes, FPU enter/exit, and timing generator lock behavior.

## Risks

- Trace calls are compiled out in most units, so developers must understand which build context defines `CREATE_TRACE_POINTS`.
- Macro arguments may not be type-checked when compiled out.
- Tracepoint payload compatibility depends on `amdgpu_dm_trace.h`, not visible in this header.

## Test/Build Signals

Build signals include successful compilation both with and without `CREATE_TRACE_POINTS`. Runtime signals are visible trace events in ftrace/perf when tracepoints are enabled, and no overhead or symbol dependency when compiled as no-ops.
