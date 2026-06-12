# Research: sources/linux/drivers/gpu/drm/i915/i915_scheduler.c

## Purpose
`i915_scheduler.c` implements i915’s priority propagation and dependency DAG management for requests. It maintains priority lists, scheduler nodes, dependency links, debug printing, scheduler-engine allocation, and slab caches for dependencies and priority queues.

## Important APIs/data structures
Exports include `i915_sched_lookup_priolist()`, `__i915_priolist_free()`, `i915_schedule()`, `i915_sched_node_init()`, `i915_sched_node_reinit()`, `__i915_sched_node_add_dependency()`, `i915_sched_node_add_dependency()`, `i915_sched_node_fini()`, `i915_request_show_with_schedule()`, `i915_sched_engine_create()`, and module init/exit. Static state includes `slab_dependencies`, `slab_priorities`, and global `schedule_lock`.

## Control flow
Priority lookup searches or inserts an rb-tree `i915_priolist`, falling back to FIFO behavior if allocation fails. `i915_schedule()` walks dependency edges iteratively to avoid recursive stack growth, bumps priorities through signaler chains, locks the request’s current scheduler engine despite virtual-engine instability, moves queued requests to higher-priority lists, and kicks the backend. Dependency add/remove functions publish RCU list links under `schedule_lock` and free allocated dependency objects at node finalization.

## Dependencies
It depends on Linux mutex/spinlock/rbtree/list primitives, i915 request helpers, `i915_priolist`, scheduler types, engine locks, and DRM printer output.

## Integration points
`i915_request.c` adds dependencies and invokes scheduling during queueing. Submission backends provide optional hooks such as `kick_backend`, `bump_inflight_request_prio`, and `schedule`.

## Risks
The code is lock and RCU sensitive. Incorrect dependency cleanup can leave dangling scheduler edges; priority allocation failure deliberately disables priority lists and changes scheduling behavior to preserve ordering.

## Test/build signals
Module init must create dependency and priority slabs. Debug builds assert rb-tree ordering and dependency invariants. Request scheduling and selftests expose priority propagation errors.
