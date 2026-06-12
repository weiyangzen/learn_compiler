# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_trace.h

## Purpose
This header defines AMD DM tracepoints for register access, atomic check/commit, plane state, DC pipe/clock state, DMUB IRQ trace data, refresh-rate tracking, FPU bracketing, OPTC locks, brightness, and ISM events.

## Important APIs/Data Structures
It declares trace events using `DECLARE_EVENT_CLASS`, `DEFINE_EVENT`, and `TRACE_EVENT`. Trace payloads reference DRM connector/CRTC/plane/framebuffer/atomic structures, DC `dc_plane_state`, `dc_stream_state`, `plane_resource`, `dc_clocks`, `dce_bw_output`, and OPTC state.

## Control Flow
The header is included by C files that call generated `trace_*` helpers. Each event captures fields in `TP_fast_assign` and formats logs in `TP_printk`. Register read/write events also increment passed counters. The file ends with `TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`, and `<trace/define_trace.h>` so Linux trace infrastructure can generate definitions.

## Dependencies
It depends on Linux tracepoint infrastructure, DRM core headers, DRM fourcc/framebuffer/atomic types, and DC core/OPTC types. Trace users must include the header in exactly the way expected by Linux tracepoint generation.

## Integration Points
Used by plane atomic check/update, DC performance services, FPU wrappers, cursor/ISM paths, brightness code, and display clock/pipe state diagnostics. It provides observability rather than direct control logic.

## Risks
Tracepoint fields dereference nested DRM/DC pointers, so callers must pass valid objects for the specific event. Format strings must match field types. Since tracepoints are ABI-like for tooling, field renames or semantic changes can break diagnostics. Register events mutate the passed count pointer as a side effect.

## Test/Build Signals
Build success validates trace macro syntax and type availability. Runtime signals are available trace events under the `amdgpu_dm` trace system, including `dcn_fpu`, `amdgpu_dm_plane_atomic_check`, `amdgpu_dm_atomic_check_finish`, and `amdgpu_dm_dc_clocks_state`.
