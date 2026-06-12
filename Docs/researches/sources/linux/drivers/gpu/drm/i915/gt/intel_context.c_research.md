# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_context.c

## Purpose
This file implements the lifecycle, pinning, active tracking, request creation, parent/child binding, runtime accounting, banning, and revocation behavior for `intel_context`.

## Important APIs/Data Structures
- Allocation/lifecycle: `intel_context_create()`, `intel_context_alloc_state()`, `intel_context_init()`, `intel_context_fini()`, `intel_context_free()`, module init/exit.
- Pinning: `__intel_context_do_pin_ww()`, `__intel_context_do_pin()`, and `__intel_context_do_unpin()`.
- Activity/request helpers: `intel_context_enter_engine()`, `intel_context_exit_engine()`, `intel_context_prepare_remote_request()`, `intel_context_create_request()`, and `intel_context_get_active_request()`.
- Policy helpers: `intel_context_bind_parent_child()`, runtime getters, `intel_context_ban()`, and `intel_context_revoke()`.

## Control Flow
Contexts are allocated from a slab, initialized with engine ops, VM references, locks, GuC state, and `i915_active` callbacks. State allocation is serialized by `pin_mutex` and delegated to `ce->ops->alloc()`. Pinning locks relevant GEM objects under a ww context, pins ring/timeline/state, runs backend `pre_pin()` and `pin()`, acquires active tracking, and publishes `pin_count`. Unpinning reverses backend state and active tracking when the pin count reaches zero. Active callbacks keep ring, timeline, and state resident while requests or remote modifications are outstanding.

## Dependencies
- GEM context/PM/object locking, `i915_active`, timelines, rings, request creation, RCU, kref, and trace infrastructure.
- Engine operation tables from `intel_context_ops`.
- GuC-specific request lists and parallel context metadata from `intel_context_types.h`.

## Integration Points
- Engine initialization creates pinned kernel contexts through this API.
- Request construction and heartbeat paths depend on context pin/timeline locking.
- Breadcrumbs use `ce->signal_lock` and context references.
- SSEU reconfiguration uses remote request preparation to update active context images.

## Risks
- Pinning order is carefully arranged to avoid `pin_mutex` versus dma-resv lock inversion.
- The async scheduling-disable unpin path changes `pin_count` ownership and can leak or prematurely unpin if mishandled.
- Parent/child parallel contexts rely on immutable binding after creation.
- RCU freeing means users must respect kref and RCU access rules.

## Test/Build Signals
- `GEM_BUG_ON()` and `GEM_WARN_ON()` validate pin counts, active state, parent/child invariants, and timeline assumptions.
- Includes `selftest_context.c` under `CONFIG_DRM_I915_SELFTEST`.
- Tracepoints record create/free/pin/unpin/ban events.
