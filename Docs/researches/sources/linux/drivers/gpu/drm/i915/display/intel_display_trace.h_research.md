# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_trace.h

## Purpose
`intel_display_trace.h` declares Linux tracepoints for display timing, update, watermark, frontbuffer, FBC, scaler, plane, and underrun events. It supplies observability for modeset and flip timing without adding ad hoc logging to hot paths.

## Important APIs/data structures
The header sets `TRACE_SYSTEM` to `i915` or `xe` depending on the build. Helper macros derive device names and stabilize pipe numbering for trace format parsers. Important events include `intel_pipe_enable`, `intel_pipe_disable`, `intel_crtc_flip_done`, `intel_pipe_crc`, `intel_cpu_fifo_underrun`, `intel_pch_fifo_underrun`, `intel_memory_cxsr`, `g4x_wm`, `vlv_wm`, `vlv_fifo_size`, plane update and scaler events, FBC activate/deactivate/nuke events, CRTC vblank work events, pipe update start/end/evade events, and frontbuffer invalidate/flush events.

Trace payloads commonly include device name, pipe name, vblank frame counter, scanline, plane name, pixel format, source/destination rectangles, watermark values, frontbuffer bits, and event origin.

## Control flow
Each `TRACE_EVENT` defines argument types, stored fields, fast assignment logic, and formatted output. The assignment blocks often read current vblank counters and scanlines from `struct intel_crtc`, iterate over CRTCs for all-pipe timing snapshots, or copy selected state from plane/watermark structures. The final `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` definitions allow `<trace/define_trace.h>` to instantiate events from `intel_display_trace.c`.

## Dependencies
The header depends on Linux tracepoint headers, string helpers, DRM rectangle formatting, and i915 display types such as `struct intel_crtc`, `struct intel_plane`, `struct intel_plane_state`, watermark value structs, and frontbuffer state. It includes `intel_crtc.h`, `intel_display_core.h`, `intel_display_limits.h`, `intel_display_types.h`, and `intel_vblank.h`.

## Integration points
Trace call sites throughout display code can call generated `trace_*` functions to emit structured events. Debuggers, ftrace/perf tooling, CI diagnostics, and bug reports can consume these events to reason about vblank timing, watermark programming, frontbuffer invalidation, and update ordering.

## Risks
Trace format is a user-visible debugging ABI for tooling; field and format changes can break parsers. The header asserts that static pipe-format strings cover all supported pipes, so increasing `I915_MAX_PIPES` requires updating trace formatting. Fast assignment code runs in tracing paths and should remain lightweight and safe for the contexts where events fire. Trace events that dereference plane or CRTC state assume the call site passes live objects.

## Test/build signals
Build signals include successful trace macro expansion, static assertions, and generated trace functions. Runtime signals include correctly formatted events under `/sys/kernel/debug/tracing/events/i915/` or `/sys/kernel/debug/tracing/events/xe/`, sane frame/scanline values, and no tracing-induced warnings in vblank or atomic update paths.
