# Research: sources/linux/drivers/gpu/drm/i915/i915_drm_client.c

## Purpose
This file implements per-DRM-file client accounting for i915. It allocates and frees `i915_drm_client` objects, reports fdinfo memory and engine runtime statistics, and tracks internal GEM objects associated with a client when procfs fdinfo support is enabled.

## Important APIs/Data Structures
- `i915_drm_client_alloc()` initializes a client kref, context list lock/list, and optionally object-accounting lock/list.
- `__i915_drm_client_free()` is the kref release callback.
- `i915_drm_client_fdinfo()` emits memory-region stats and engine runtime/capacity lines for DRM fdinfo.
- `i915_drm_client_add_object()`, `i915_drm_client_remove_object()`, and `i915_drm_client_add_context_objects()` attach internal objects to client accounting under `CONFIG_PROC_FS`.
- `uabi_class_names[]` maps UABI engine classes to fdinfo names.

## Control Flow
Allocation returns a zeroed client with initialized synchronization. fdinfo first gathers memory stats for public GEM handles from `file->object_idr` under `file->table_lock`, then gathers internal client objects through the RCU-protected `client->objects_list`. It prints per-memory-region private/shared/resident/active/purgeable data via DRM memory-stat helpers.

Engine accounting is only printed for graphics version 8 and newer. For each UABI class, it starts with `client->past_runtime[class]`, then walks live contexts under RCU and sums `intel_context_get_total_runtime_ns()` for engines in that class. If the device has capacity for that class, it prints `drm-engine-*`; if capacity is greater than one, it also prints `drm-engine-capacity-*`.

Object attachment takes a client reference, places the object on the RCU list under `objects_lock`, and removal deletes it with `list_del_rcu()` before dropping the reference. Context object attachment includes context state and non-legacy ring backing objects.

## Dependencies
The implementation depends on GEM context iteration, GEM object lifetime helpers, memory-region iteration, DMA reservation signaling for active detection, shrinkability/madvise state for purgeable accounting, DRM fdinfo conventions, and RCU/list/spinlock primitives.

## Integration Points
`i915_gem_open()` creates one client per DRM file and stores it in `drm_i915_file_private`. `i915_driver_postclose()` drops the client reference. `i915_drm_client_fdinfo()` is registered as the DRM driver's fdinfo callback when procfs is enabled. Context and object creation code can call the add/remove helpers to make internal allocations visible in fdinfo.

## Risks
The object list is RCU-protected and refcounted; incorrect ordering can lead to use-after-free or leaked client references. fdinfo output names follow DRM usage-stat expectations, so renaming or changing units can break userspace tools. Memory stats are approximate snapshots: public handle iteration, internal object lists, and reservation signaling can race with object activity.

## Test/Build Signals
`CONFIG_PROC_FS` builds should compile the full fdinfo and object-tracking paths; non-procfs builds should use inline no-op helpers from the header. Runtime validation includes `/proc/<pid>/fdinfo/<fd>` showing memory stats, engine runtimes, and capacities, plus clean client/object reference teardown on file close.
