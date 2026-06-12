# Research: sources/linux/drivers/gpu/drm/i915/i915_active.c

## Purpose
`i915_active.c` implements GPU activity tracking for i915 resources. It tracks the latest fence per timeline plus an exclusive fence, lets callers wait or add dependencies on all tracked GPU work, and invokes activation/retirement callbacks when a resource transitions between idle and active.

## Important APIs/Data Structures
- Public APIs include `__i915_active_init()`, `i915_active_add_request()`, `i915_active_set_exclusive()`, `i915_active_acquire()`, `i915_active_acquire_if_busy()`, `i915_active_release()`, `__i915_active_wait()`, `i915_request_await_active()`, `i915_sw_fence_await_active()`, `i915_active_fini()`, barrier helpers, active-fence setters, refcounted `i915_active_create/get/put()`, and module init/exit.
- `struct active_node` stores one tracked timeline in the rb-tree: rb node, embedded `i915_active_fence`, parent `i915_active`, and timeline fence context.
- `slab_cache` is a module-level cache for `active_node` objects.
- Barrier nodes reuse `i915_active_fence` callback/list storage and mark `active->fence` as an error pointer until attached to a kernel-context barrier request.
- `ref->cache` is an MRU node used to avoid rb-tree searches and to retain one node across idle periods.

## Control Flow
1. Initialization sets locks, rb-tree, cache, exclusive fence, work item, callbacks, flags, and debug-object state.
2. `i915_active_acquire()` either increments the active count or calls the user `active()` callback under `ref->mutex`, then marks the tracker active.
3. Adding a request acquires the tracker, finds or allocates a timeline node, replaces any pending barrier for that timeline, updates the active fence, and ensures the new request awaits the previous fence on the same active slot.
4. Fence callbacks (`node_retire()` and `excl_retire()`) clear the active fence via cmpxchg and drop active references.
5. Retirement decrements `ref->count`; when it reaches zero under `tree_lock`, it removes inactive rb-tree nodes, keeps one cache node, calls the user `retire()` callback, and wakes waiters.
6. Waiting enables lazy fence signaling, waits on the active object's wait variable until idle, and flushes deferred retirement work.
7. Await helpers add all relevant active fences to an `i915_request` or `i915_sw_fence`, optionally adding a barrier wait that completes when the active tracker idles.
8. Barrier acquisition preallocates per-engine active nodes, installs proto-nodes into the active tree, and later attaches them to kernel-context barrier requests.

## Dependencies
- Uses Linux dma-fence, RCU, rb-tree, llist, mutex, spinlock, workqueue, debugobjects, and slab cache APIs.
- Uses i915 request, timeline, engine, engine PM, ring, and heartbeat/barrier infrastructure.
- Depends on `i915_active_types.h` for the public object layout and `i915_active.h` for API declarations.
- Optional selftests are included from `selftests/i915_active.c` when `CONFIG_DRM_I915_SELFTEST` is enabled.

## Integration Points
- GEM objects, VMAs, buffer pools, contexts, and other i915 resources embed `struct i915_active` to defer freeing or mutation until GPU use drains.
- Request submission paths call `i915_active_add_request()` and `i915_active_fence_set()` to update object/timeline activity.
- Synchronization paths call `i915_request_await_active()` or `i915_sw_fence_await_active()` to serialize new work against existing tracked work.
- Barrier helpers integrate with engine kernel contexts and `engine->barrier_tasks`.

## Risks
- This file is concurrency-sensitive: active count, RCU fence pointers, callback lists, rb-tree nodes, barrier llists, and workqueue retirement must stay ordered.
- `__i915_active_fence_set()` handles SLAB reuse hazards by taking references before cmpxchg; weakening that sequence can create dependency loops or use-after-free.
- Barrier nodes intentionally overload fence callback/list storage; type or layout changes in `i915_active_fence` can break this encoding.
- Callers waiting on an active object must manage lifetime because retirement callbacks may free the owner immediately after idle.
- Error paths during barrier preallocation must drop active refs and engine PM refs exactly once.

## Test/Build Signals
- `i915_active_module_init()` must create `slab_cache`; module exit must destroy it.
- Enable `CONFIG_DRM_I915_SELFTEST` to build and run active-tracker selftests.
- Runtime signals include no debugobjects warnings, no work pending at `i915_active_fini()`, no active count leaks, and successful waits/awaits under multi-engine workloads.
- Stress tests should cover concurrent request submission, exclusive fences, barrier insertion, object destruction after GPU use, interruptible waits, and retirement callbacks that can sleep.
