# Research: sources/linux/drivers/gpu/drm/i915/i915_scheduler_types.h

## Purpose
`i915_scheduler_types.h` defines the data model for i915 request scheduling: priority attributes, DAG nodes, dependency edges, and per-backend scheduler engine state.

## Important APIs/data structures
Core structures are `struct i915_sched_attr`, `struct i915_sched_node`, `struct i915_dependency`, and `struct i915_sched_engine`. Flags include `I915_SCHED_HAS_EXTERNAL_CHAIN`, `I915_DEPENDENCY_ALLOC`, `I915_DEPENDENCY_EXTERNAL`, and `I915_DEPENDENCY_WEAK`. Iteration macros `for_each_waiter()` and `for_each_signaler()` expose lockless/RCU walks.

## Control flow
This header does not execute code, but its structures encode scheduling flow. Requests track upstream signalers and downstream waiters. Scheduler engines maintain request lists, hold lists, rb-tree priority queues, a default priority list, tasklet submission state, queue priority hints, and backend callback hooks.

## Dependencies
It includes Linux list primitives, `gt/intel_engine_types.h`, and `i915_priolist_types.h`; it forward-declares i915 request, engine, and private device types.

## Integration points
`struct i915_request` embeds an `i915_sched_node`. Engine backends own `i915_sched_engine` objects and fill callbacks for scheduling, priority bumping, retirement, and backend kicks.

## Risks
These structures are shared across lockless and RCU readers. Changing list membership, flags, or callback expectations can break priority inheritance, dependency ordering, or submission backend compatibility.

## Test/build signals
Build coverage validates type visibility. Runtime signals include scheduler priority behavior, request dependency dumps, lockdep, and debug assertions in `i915_scheduler.c`.
