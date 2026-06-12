# Research: sources/linux/drivers/gpu/drm/i915/i915_active_types.h

## Purpose
`i915_active_types.h` defines the storage layout for i915 active trackers and active fences. It is separated from the API header so other structures can embed the types without pulling in all active-tracking functions.

## Important APIs/Data Structures
- `struct i915_active_fence` contains an RCU-protected `dma_fence *` and a `dma_fence_cb` callback node.
- `struct i915_active` contains the active reference count, activation mutex, rb-tree lock/tree/cache for per-timeline nodes, preallocated exclusive fence, flags, active/retire callbacks, retirement work item, and preallocated barrier llist.
- `struct active_node` is forward-declared; implementation details live in `i915_active.c`.
- `I915_ACTIVE_RETIRE_SLEEPS` indicates that retirement must be deferred to workqueue context because the retire callback may sleep.

## Control Flow
The header does not implement control flow. It defines fields that `i915_active.c` manipulates during active acquisition, fence updates, barrier insertion, waiting, and retirement.

## Dependencies
- Includes Linux atomic, dma-fence, llist, mutex, rb-tree, RCU, and workqueue headers.
- Consumers must include `i915_active.h` for initialization and operational APIs.

## Integration Points
- Embedded in i915 resource structures that need GPU activity tracking.
- `i915_active_fence` is embedded both as the exclusive active slot and inside private per-timeline `active_node` objects.
- Barrier logic depends on `preallocated_barriers` and the callback node inside `i915_active_fence`.

## Risks
- The layout is used by container-of conversions and callback/list overloading in `i915_active.c`; field changes have high blast radius.
- `excl` is a preallocated active fence, so callers can track exclusive activity without allocation, but misuse can conflate exclusive and shared timeline semantics.
- The `flags` bit definitions must stay synchronized with implementation behavior.

## Test/Build Signals
- Build failures in active tracker users are the primary signal after layout changes.
- Runtime signals are absence of active-node leaks, callback corruption, RCU misuse warnings, and lockdep complaints under GPU workload stress.
