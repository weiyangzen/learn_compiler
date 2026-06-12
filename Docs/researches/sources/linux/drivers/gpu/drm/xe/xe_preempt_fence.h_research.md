# Research: sources/linux/drivers/gpu/drm/xe/xe_preempt_fence.h

## Purpose
`xe_preempt_fence.h` declares allocation, arming, creation, list-link helpers, and type checks for Xe preempt fences.

## Important APIs/Data Structures
- `xe_preempt_fence_create()`, `xe_preempt_fence_alloc()`, `xe_preempt_fence_arm()`, and `xe_preempt_fence_free()` manage fence lifetime.
- `to_preempt_fence()` converts an embedded `dma_fence` to `struct xe_preempt_fence`.
- `xe_preempt_fence_link()` returns the embedded list node for unarmed pending lists.
- `to_preempt_fence_from_link()` converts the list node back to the fence object.
- `xe_fence_is_xe_preempt()` tests a generic fence.

## Control Flow
The inline helpers only perform container conversions and list-link access. Runtime signaling behavior is implemented in `xe_preempt_fence.c`.

## Dependencies
The header includes `xe_preempt_fence_types.h` and forward-declares `struct list_head`.

## Integration Points
- VM and scheduler code can keep unarmed fences on lists, then arm them against exec queues.
- Generic dma-fence consumers can identify preempt fences through the type check.

## Risks
- Link helpers are only valid before arming or while the object is intentionally on the pending list; arming deletes the link from the list.
- Container conversions assume the fence really is a Xe preempt fence, except when guarded by `xe_fence_is_xe_preempt()`.

## Test/Build Signals
- Compile coverage validates inline conversions against `struct xe_preempt_fence`.
- Runtime tests for preempt-fence mode validate arm/free lifetime rules.
