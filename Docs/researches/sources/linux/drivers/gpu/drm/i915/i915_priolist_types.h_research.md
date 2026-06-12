# Research: sources/linux/drivers/gpu/drm/i915/i915_priolist_types.h

## Purpose
`i915_priolist_types.h` defines priority constants and the request list node used by i915 scheduling code. It provides named internal priorities around the UAPI user priority range and reserves special values for heartbeat, display, barrier, and unpreemptable work.

## Important APIs/data structures
- `I915_PRIORITY_MIN`, `I915_PRIORITY_NORMAL`, and `I915_PRIORITY_MAX` bracket or mirror UAPI context priority definitions.
- `I915_PRIORITY_HEARTBEAT` identifies preemptive health-monitor work.
- `I915_PRIORITY_DISPLAY` identifies interactive pageflip-related work.
- `I915_PRIORITY_INVALID` is the smallest priority value that cannot be bumped.
- `I915_PRIORITY_UNPREEMPTABLE` is `INT_MAX` and is used for requests containing performance queries that must stay on hardware once active.
- `I915_PRIORITY_BARRIER` sits just below unpreemptable.
- `struct i915_priolist` stores a list of requests, an rb-tree node, and the priority represented by that node.

## Control flow
- This header contains no functions. Scheduling code inserts `i915_priolist` nodes into an rb-tree keyed by priority and chains requests with the same priority through `requests`.
- The unpreemptable priority comment documents a control-flow expectation in execlist scheduling: performance-query requests are scheduled at default priority but treated as maximum priority once they reach hardware ports.

## Dependencies
- Includes Linux list and rbtree types.
- Includes i915 DRM UAPI definitions for user priority constants.

## Integration points
- Used by i915 scheduler/execlist code that groups requests by priority.
- The performance-query priority constants integrate with the perf/OA path because some OA or MI_REPORT_PERF_COUNT query workloads must avoid preemption to preserve measurement semantics.

## Risks
- Priority constants must preserve ordering. Any insertion above `I915_PRIORITY_UNPREEMPTABLE` would invalidate the guarantee that no request can preempt performance-query work.
- User priority boundaries depend on UAPI constants; changing UAPI values can alter internal scheduling behavior.
- `I915_PRIORITY_INVALID` uses `INT_MIN`; arithmetic on priorities must avoid underflow and invalid bumping.

## Test/build signals
- Build checks confirm scheduler users see consistent list/rbtree definitions.
- Scheduler tests should cover priority ordering, barriers, heartbeat/display ordering, and unpreemptable requests staying active once selected.
- Perf query tests are relevant because their correctness can depend on the unpreemptable scheduling rule.
