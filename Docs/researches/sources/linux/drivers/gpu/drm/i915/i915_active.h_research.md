# Research: sources/linux/drivers/gpu/drm/i915/i915_active.h

## Purpose
`i915_active.h` declares the public GPU activity tracking API. It explains the fence model used by i915 resources and provides helpers for tracking, waiting on, and awaiting GPU activity across timelines.

## Important APIs/Data Structures
- Active-fence APIs: `__i915_active_fence_init()`, `INIT_ACTIVE_FENCE()`, `__i915_active_fence_set()`, `i915_active_fence_set()`, `i915_active_fence_get()`, and `i915_active_fence_isset()`.
- Active-object APIs: `i915_active_init()`, `__i915_active_init()`, `i915_active_add_request()`, `i915_active_set_exclusive()`, `i915_active_wait()`, `__i915_active_wait()`, `i915_active_acquire()`, `i915_active_acquire_if_busy()`, `i915_active_release()`, and `i915_active_fini()`.
- Await APIs: `i915_sw_fence_await_active()` and `i915_request_await_active()` with flags `I915_ACTIVE_AWAIT_EXCL`, `I915_ACTIVE_AWAIT_ACTIVE`, and `I915_ACTIVE_AWAIT_BARRIER`.
- Barrier APIs: `i915_active_acquire_preallocate_barrier()`, `i915_active_acquire_barrier()`, and `i915_request_add_active_barriers()`.
- Refcounted allocation APIs: `i915_active_create()`, `i915_active_get()`, and `i915_active_put()`.

## Control Flow
The header describes the intended sequence: initialize an embedded active tracker, acquire it before adding GPU work, add per-request fences as work is submitted, release after updates, optionally wait or await activity, and finalize only when idle.

## Dependencies
- Includes `i915_active_types.h` for object definitions.
- Includes `i915_request.h` because many helpers operate directly on i915 requests.
- Uses Linux lockdep keys, RCU fence access, dma-fence references, and i915 software fences.

## Integration Points
- Embedded in GEM and GT objects that need delayed retirement after GPU use.
- Request construction paths call the await helpers to build ordering dependencies.
- The inline `__i915_request_await_exclusive()` bridges exclusive active fences into request dependency setup.
- Module init/exit hooks are called by i915 module lifecycle.

## Risks
- The API relies on callers preserving timeline ordering when setting active fences.
- `i915_active_fence_isset()` can return stale busy information because retirement is lazy; callers must not use it as a strict idle test.
- `__i915_active_acquire()` assumes an already active object and asserts nonzero count.
- Lock-class specialization in `i915_active_init()` is important for lockdep; bypassing it can create false or hidden dependency cycles.

## Test/Build Signals
- Any change to declarations should compile against all users of embedded active trackers and request await paths.
- Runtime signals include correct behavior of `i915_active_wait()`, no lockdep regressions, and successful object retirement after GPU completion.
- Selftests for `i915_active.c` are the strongest targeted test signal when enabled.
