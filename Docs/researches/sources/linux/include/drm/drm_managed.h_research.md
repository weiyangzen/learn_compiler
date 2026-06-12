# Research: sources/linux/include/drm/drm_managed.h

## Purpose
`drm_managed.h` declares DRM-managed resource helpers. These APIs attach cleanup actions and allocations to a `drm_device` so resources are released in reverse order during the final `drm_dev_put()`.

## Important APIs/Data Structures
- `drmres_release_t` is the release callback signature.
- `drmm_add_action()` and `__drmm_add_action()` register a named cleanup action.
- `drmm_add_action_or_reset()` and its underlying function run the action immediately if registration fails.
- `drmm_release_action()` removes and runs a registered action.
- Managed allocation helpers include `drmm_kmalloc()`, `drmm_kzalloc()`, `drmm_kmalloc_array()`, `drmm_kcalloc()`, `drmm_kstrdup()`, and `drmm_kfree()`.
- `drmm_mutex_init()` initializes a mutex and registers a managed cleanup action.
- `drmm_alloc_ordered_workqueue()` allocates a managed ordered workqueue.

## Control Flow
Drivers register cleanup callbacks and allocate resources against a DRM device during setup. At final device release, actions execute in reverse registration order. The `or_reset` variant is intended for setup paths where failure after resource acquisition should immediately unwind that one resource. Inline allocation helpers check multiplication overflow before array allocation.

## Dependencies
The header uses Linux GFP flags, overflow helpers, types, mutexes, and workqueue declarations. It forward-declares `drm_device`.

## Integration Points
Managed resources are used throughout DRM driver setup: mode config initialization, KMS object cleanup, mutex/workqueue lifetimes, and driver-private allocations tied to `drm_device` lifetime rather than probe/remove manually paired frees.

## Risks
Cleanup ordering is reverse-registration, so registration order matters for resources that depend on each other. `drmm_release_action()` needs the same action/data pair that was registered. Managed lifetime is tied to DRM device release, which can be later than platform device remove; resources with stricter teardown requirements need explicit action release or separate lifetime handling.

## Test/Build Signals
Build requires Linux managed allocation primitives, workqueues, and mutex APIs. Tests should cover reverse-order cleanup, `or_reset` immediate cleanup on registration failure, overflow rejection in array helpers, `drmm_kfree()` removing managed allocations, mutex cleanup action registration, and workqueue destruction.
