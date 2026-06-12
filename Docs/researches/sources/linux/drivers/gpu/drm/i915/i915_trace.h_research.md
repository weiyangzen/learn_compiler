# Research: sources/linux/drivers/gpu/drm/i915/i915_trace.h

## Purpose
`i915_trace.h` defines the i915 tracepoint interface for GEM object lifecycle, VMA binding, eviction, requests, waits, PPGTT, contexts, and optional low-level request/context events. It feeds Linux ftrace/perf instrumentation.

## Important APIs/data structures
The file uses `TRACE_EVENT`, `DECLARE_EVENT_CLASS`, and `DEFINE_EVENT` to declare events such as `i915_gem_object_create`, `i915_gem_shrink`, `i915_vma_bind`, `i915_vma_unbind`, `i915_gem_evict`, `i915_request_queue`, `i915_request_add`, `i915_request_retire`, `i915_request_wait_begin`, `i915_request_wait_end`, `i915_ppgtt_create`, `i915_ppgtt_release`, `i915_context_create`, and `i915_context_free`. Low-level tracepoints compile only with `CONFIG_DRM_I915_LOW_LEVEL_TRACEPOINTS`; otherwise inline no-op stubs are provided.

## Control flow
At compile time, trace macros generate tracepoint structs, assignment code, and print formats. The bottom of the file sets `TRACE_INCLUDE_PATH`/`TRACE_INCLUDE_FILE` and includes `trace/define_trace.h` outside the include guard as required by Linux tracing.

## Dependencies
It includes Linux tracepoint/stringify/types, DRM device structures, `gt/intel_engine.h`, and `i915_drv.h`.

## Integration points
Request code, GEM memory management, VM code, context code, and engine submission paths call generated `trace_*` functions for diagnostics.

## Risks
Trace assignment fields dereference live driver objects; tracepoints must not be called after object lifetime ends. Configuration-gated no-op stubs mean diagnostics differ across builds.

## Test/build signals
Build validates trace macro syntax and generated tracepoint code through `i915_trace_points.c`. Runtime signals are visible trace events under ftrace/perf when enabled.
