# Research: sources/linux/drivers/gpu/drm/i915/i915_gpu_error.h

## Purpose
This header defines the in-memory schema and public API for i915 GPU error capture and reset counters. It provides real declarations when error capture is enabled and no-op stubs when disabled.

## Important APIs/Data Structures
- `struct i915_vma_coredump` stores captured VMA metadata and page list.
- `struct i915_request_coredump` stores fence/request identity, flags, scheduling, head, and tail.
- `struct intel_engine_coredump` stores engine registers, active request offsets, context details, execlist entries, VM info, GuC capture pointers, and captured VMAs.
- `struct intel_gt_coredump` stores GT registers, fences, GT info, uC state, and engine dumps.
- `struct i915_gpu_coredump` stores top-level timestamps, device state, GT dumps, params, formatted scatterlist, and display snapshot.
- `struct i915_gpu_error` stores the first saved error and global/per-engine reset counters.
- `struct drm_i915_error_state_buf` is the formatting buffer state.
- APIs include capture allocation, engine request/VMA addition, VMA capture prepare/finish, error-store/reset/disable, copy-to-buffer, refcount put/get, and debugfs/sysfs registration.

## Control Flow
Inline helpers read global and per-engine reset counts and increment engine reset counters. If `CONFIG_DRM_I915_CAPTURE_ERROR` is disabled, capture functions become no-ops or return `NULL`, allowing callers to compile without conditional code. If enabled, callers allocate coredumps, capture data, store the first error, expose it, and eventually drop krefs through `i915_gpu_coredump_put()`.

## Dependencies
It includes atomic/kref/ktime/sched, DRM MM, engine/GT/uC firmware types, device info, GEM/GTT, params, and scheduler definitions.

## Integration Points
GT reset/hang code, driver removal, debugfs/sysfs setup, GuC capture code, display snapshot code, and diagnostics consume this API. `drm_i915_private` embeds `struct i915_gpu_error`.

## Risks
The coredump structures mirror hardware and internal object state; adding fields requires matching allocation, capture, print, and cleanup updates. Config stubs must preserve caller expectations. Reset counters are atomic but saved coredump pointers require the lock/refcount protocol.

## Test/Build Signals
Builds with capture enabled and disabled should compile. Runtime hang tests should save a first error, report reset counts, allow reading and clearing, and free all captured memory.
