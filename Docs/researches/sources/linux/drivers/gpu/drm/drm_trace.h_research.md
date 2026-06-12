# Research: sources/linux/drivers/gpu/drm/drm_trace.h

## Purpose

This header defines DRM tracepoints for vblank event handling. It declares trace event formats for vblank timestamp sampling, queued vblank events, and delivered vblank events.

## Important APIs/Data Structures

The trace system is named `drm`, with `TRACE_INCLUDE_FILE` set to `drm_trace`. Defined tracepoints are `drm_vblank_event`, `drm_vblank_event_queued`, and `drm_vblank_event_delivered`. The queued and delivered events include a `struct drm_file *`, CRTC index, and sequence number; the timestamp event includes CRTC, sequence, `ktime_t`, and high-precision flag.

## Control Flow

This header has no standalone runtime logic. Included normally, it declares tracepoints. Included with `CREATE_TRACE_POINTS` in `drm_trace_points.c`, it emits the tracepoint definitions through `trace/define_trace.h`.

## Dependencies

The header depends on Linux tracepoint infrastructure, `ktime_t` types, `struct drm_file` forward declaration, and the relative include path used by trace generation.

## Integration Points

DRM vblank code can call the generated trace hooks to expose vblank event state to ftrace/perf/tracefs. `drm_trace_points.c` is the single compilation unit that creates the tracepoint objects.

## Risks

Tracepoint field layouts are ABI-like for tracing consumers, so changing names or fields can break scripts. `TRACE_INCLUDE_PATH` must remain consistent with the file's source location for trace generation.

## Test/Build Signals

Build signals include successful compilation of `drm_trace_points.c` and generated trace headers. Runtime signals include the presence of DRM vblank events under tracefs and correct formatted output for queued, delivered, and timestamp events.
