# Research: sources/linux/drivers/gpu/drm/i915/i915_scheduler.h

## Purpose
`i915_scheduler.h` declares the scheduler API used by request creation, submission backends, and debug paths. It also provides small inline helpers for scheduler engine reference counting, empty checks, tasklet active locking, and backend-disabled checks.

## Important APIs/data structures
The header exposes `i915_sched_node_init()`, `i915_sched_node_reinit()`, `__i915_sched_node_add_dependency()`, `i915_sched_node_add_dependency()`, `i915_sched_node_fini()`, `i915_schedule()`, `i915_sched_lookup_priolist()`, `i915_priolist_free()`, `i915_sched_engine_create()`, `i915_sched_engine_get()`, `i915_sched_engine_put()`, `i915_sched_engine_is_empty()`, `i915_sched_engine_reset_on_empty()`, `i915_sched_engine_active_lock_bh()`, `i915_request_show_with_schedule()`, and module lifecycle functions.

## Control flow
Most behavior is implemented in `i915_scheduler.c`; inline helpers handle reference acquisition/release through `kref`, reset `no_priolist` once queues empty, and serialize tasklet execution by disabling bottom halves and taking the tasklet run lock.

## Dependencies
It includes Linux bit/list/kernel headers, `i915_scheduler_types.h`, and `i915_tasklet.h`.

## Integration points
Request code uses the dependency and scheduling APIs. Engine backends use scheduler-engine helpers to manage queue state and tasklet locking. Debug printers use the schedule-aware request display function.

## Risks
Incorrect use of active tasklet locking can deadlock or race submission tasklets. `i915_priolist_free()` only frees non-default priority lists, so callers must preserve that convention.

## Test/build signals
Compilation catches API drift between scheduler users and the implementation. Runtime scheduler tests, request retirement, and lockdep are the main validation signals.
