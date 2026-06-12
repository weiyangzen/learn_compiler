# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_timeline.c

## Purpose
`intel_timeline.c` implements i915 request timeline allocation, pinning, HW status page sequence storage, active-list tracking, sequence number allocation, semaphore HWSP reads, retirement, and debug dumping.

## Important APIs/data structures
- Creation: `__intel_timeline_create()` and `intel_timeline_create_from_engine()`.
- GT lifecycle: `intel_gt_init_timelines()` and `intel_gt_fini_timelines()`.
- Pinning/activity: `intel_timeline_pin()`, `__intel_timeline_pin()`, `intel_timeline_unpin()`, `intel_timeline_enter()`, and `intel_timeline_exit()`.
- Sequence state: `intel_timeline_reset_seqno()`, `intel_timeline_get_seqno()`, and `intel_timeline_read_hwsp()`.
- Lifetime/debug: `__intel_timeline_free()` and `intel_gt_show_timelines()`.
- Selftest export: `intel_timeline_pin_map()`.

## Control flow
Timeline creation initializes kref, pin count, GT pointer, HWSP VMA, sequence pointer, fence context, mutex, request list, syncmap, and active object. If no global HWSP is supplied, it allocates a page-sized internal GEM object and marks the timeline as having an initial breadcrumb. Engine-created timelines borrow the engine status page and link into `engine->status_page.timelines`.

Pinning maps the HWSP if needed, pins the GGTT VMA high, computes the GGTT HWSP offset, acquires the active object, and increments the atomic pin count with race handling. Entering a timeline requires `tl->mutex`, increments active count, resets the HWSP seqno when transitioning from idle, and links the timeline to `gt->timelines.active_list`. Exiting decrements active count, removes the active-list entry when idle, and frees the syncmap.

Sequence allocation advances by one or two depending on `has_initial_breadcrumb`. On wraparound for timelines with initial breadcrumbs, `__intel_timeline_get_seqno()` moves the HWSP offset within the page, avoids a bit-5 MI_FLUSH_DW address issue, resets the new HWSP slot, and advances again. HWSP read setup uses RCU to acquire the source timeline only if active and incomplete, returns `1` when already complete, rejects kernel-context timelines with `-EINVAL`, and attaches the destination request to the active tracker.

## Dependencies
The file depends on DRM cache/printing, GEM internal object creation and mapping, `i915_active`, `i915_syncmap`, GT state, ring helpers, request state, DMA fence contexts, RCU, atomics, mutexes, GGTT pinning, and list helpers.

## Integration points
Timelines back request ordering and breadcrumbs. Legacy ring submission creates engine timelines from the status page. Request code uses sequence numbers and HWSP offsets. GT debug paths call `intel_gt_show_timelines()` to inspect active requests. Timeline syncmap helpers declared in the header track per-context dependency barriers.

## Risks
Pin count and active count intentionally serve different lifetimes; conflating them can unpin an HWSP while requests are live or keep stale active-list entries. HWSP is treated as volatile across idle/suspend, so missing `intel_timeline_reset_seqno()` can make new requests appear already complete. Sequence wraparound requires moving HWSP storage for semaphore correctness. `intel_gt_show_timelines()` drops and reacquires the active-list spinlock while iterating, so list/refcount handling is delicate.

## Test/build signals
Under `CONFIG_DRM_I915_SELFTEST`, the file includes `gt/selftests/mock_timeline.c` and `gt/selftest_timeline.c`. `intel_timeline_pin_map()` is exported for selftests. Runtime assertions include `GEM_BUG_ON` checks for pin counts, request lists, HWSP bounds, and sequence completion ordering.
