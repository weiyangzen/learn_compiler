# Research: sources/linux/drivers/gpu/drm/drm_managed.c

## Purpose

`drm_managed.c` implements DRM-device-managed resources, similar in spirit to device-managed resources but tied to the lifetime of `struct drm_device`. This matters because a DRM device can outlive the physical device while userspace still holds files or handles.

It provides managed cleanup actions and managed memory allocations that are released on the final `drm_dev_put()` in reverse allocation/action order.

## Important APIs/Data Structures

Internal resource nodes are represented by `struct drmres_node` and `struct drmres`. Each node stores a list entry, release callback, debug name, size, and aligned trailing data storage.

Important functions include `drm_managed_release()`, `drmm_add_final_kfree()`, `__drmm_add_action()`, `__drmm_add_action_or_reset()`, `drmm_release_action()`, `drmm_kmalloc()`, `drmm_kstrdup()`, `drmm_kfree()`, `__drmm_mutex_release()`, and `__drmm_workqueue_release()`.

The resource list and final container pointer live in `dev->managed.resources`, `dev->managed.lock`, and `dev->managed.final_kfree`.

## Control Flow

Resource allocation goes through `alloc_dr()`, which checks `sizeof(*dr) + size` for overflow, allocates node-plus-data memory with caller tracking, zeroes metadata, initializes the list entry, stores the release callback and size, and returns the new resource.

`add_dr()` pushes new resources to the front of the device managed list under `managed.lock`, giving final release reverse-order semantics. `drm_managed_release()` iterates the list safely from front to back, calls each release callback with its stored data pointer when present, deletes the list entry, and frees the wrapper.

`__drmm_add_action()` wraps an arbitrary release action and optional data pointer into a resource node. `__drmm_add_action_or_reset()` immediately calls the action if registration fails. `drmm_release_action()` finds a matching registered action in reverse order, removes it under the spinlock, invokes it immediately, and frees the node.

`drmm_kmalloc()` registers memory as a managed resource with no release callback and returns the trailing data area. `drmm_kstrdup()` builds on it. `drmm_kfree()` finds the matching trailing data pointer in the managed list, removes the node, and frees it early.

## Dependencies

The file depends on DRM managed-resource declarations, DRM device internals, debug printing, Linux lists, spinlocks, slab allocation, mutexes, and workqueue destruction APIs. It includes `drm_internal.h` for internal release declarations.

## Integration Points

Drivers and DRM core helpers use the public `drmm_*` wrappers declared outside this file to tie resources to `struct drm_device` lifetime. `drm_managed_release()` is called from DRM device teardown. `drmm_add_final_kfree()` records the outer allocation containing the `drm_device` for final free handling by the broader DRM device allocation path.

The mutex and workqueue release helpers are callback targets for managed mutex/workqueue wrapper macros elsewhere in DRM headers.

## Risks

The resource list is spinlock-protected for add/remove, but release actions themselves run after list traversal selection and must obey their own locking/lifetime rules. `drmm_release_action()` warns if a matching action is not found, so callers must pass the same callback and data used at registration.

Memory ownership can be confusing because `drmm_kfree()` must receive exactly the trailing data pointer returned by `drmm_kmalloc()`. `drmm_add_final_kfree()` has pointer-range warnings to catch invalid containers, but misuse can still cause lifetime bugs outside this file.

## Test/Build Signals

Build signals include exports for `__drmm_add_action`, `__drmm_add_action_or_reset`, `drmm_release_action`, `drmm_kmalloc`, `drmm_kstrdup`, `drmm_kfree`, `__drmm_mutex_release`, and `__drmm_workqueue_release`. Runtime tests should verify reverse release order, early release removal, action-or-reset failure behavior, managed allocation/free matching, overflow rejection in `alloc_dr()`, and concurrent add/remove safety.
