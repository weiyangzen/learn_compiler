# Research: sources/linux/drivers/gpu/drm/drm_gem.c

## Purpose

This file implements the DRM GEM core: device-level GEM initialization, object initialization and teardown, per-file GEM handle tables, global flink names, fake mmap offsets, shmem page extraction, userspace mmap dispatch, dma-reservation locking helpers, vmap/vunmap dispatch, and generic LRU shrinker support. It is the common substrate consumed by the more specialized GEM DMA, shmem, TTM, VRAM, framebuffer, and atomic helpers.

## Important APIs/Data Structures

- `struct drm_gem_object` is the central object. The file initializes its device, size, handle count, refcount, reservation object, `vma_node`, and optional shmem `filp`.
- `drm_gem_init()` sets up `drm_device.object_name_idr`, `object_name_lock`, and `vma_offset_manager`; `drm_gem_huge_mnt_create()` optionally adds a device-managed huge tmpfs mount for shmem-backed objects.
- `drm_gem_object_init()` creates shmem-backed objects, while `drm_gem_private_object_init()` initializes objects whose backing storage is owned by the driver or helper layer.
- Handle APIs include `drm_gem_handle_create()`, `drm_gem_handle_create_tail()`, `drm_gem_handle_delete()`, `drm_gem_object_lookup()`, and `drm_gem_objects_lookup()`.
- mmap APIs include `drm_gem_create_mmap_offset_size()`, `drm_gem_create_mmap_offset()`, `drm_gem_mmap()`, `drm_gem_mmap_obj()`, and `drm_gem_get_unmapped_area()`.
- Synchronization and memory APIs include `drm_gem_get_pages()`, `drm_gem_put_pages()`, `drm_gem_dma_resv_wait()`, `drm_gem_lock_reservations()`, `drm_gem_unlock_reservations()`, `drm_gem_vmap()`, and `drm_gem_vunmap()`.
- LRU helpers are built around `struct drm_gem_lru`, `drm_gem_lru_move_tail()`, `drm_gem_lru_remove()`, `drm_gem_lru_scan()`, and `drm_gem_evict_locked()`.

## Control Flow

- Device setup calls `drm_gem_init()`, which creates the name IDR and VMA offset manager and registers a managed cleanup action.
- Object creation paths call either `drm_gem_object_init()` for anonymous shmem storage or `drm_gem_private_object_init()` for externally backed objects. The shmem path also installs a file in `obj->filp`.
- Publishing an object to userspace runs through `drm_gem_handle_create()`. It takes `object_name_lock`, bumps the object handle reference, allocates an IDR handle under `file_priv->table_lock`, grants VMA-node access, invokes optional driver `open`, and then publishes the object into the handle table.
- Handle deletion replaces the IDR entry with `NULL`, invokes optional driver `close`, removes PRIME handle tracking, revokes mmap permission, decrements GEM handle references, and finally removes the IDR slot.
- Flink ioctls manage global names in `dev->object_name_idr`: `drm_gem_flink_ioctl()` assigns a name to a handle, and `drm_gem_open_ioctl()` resolves a name into a new per-file handle.
- mmap uses a fake offset. `drm_gem_dumb_map_offset()` creates an offset for a handle; `drm_gem_mmap()` later looks up the offset in `vma_offset_manager`, verifies per-file permission, and delegates setup to `drm_gem_mmap_obj()`.
- `drm_gem_get_pages()` reads and pins all shmem folios for an object, while `drm_gem_put_pages()` marks pages dirty/accessed as requested and releases the batch.
- Multi-object reservation locking uses ww-mutex deadlock handling: lock all objects, retry with `dma_resv_lock_slow_interruptible()` on `-EDEADLK`, and finalize the acquire context on success or failure.
- LRU scanning temporarily moves skipped objects to a local LRU, tries to take a live object reference and reservation lock, calls a driver shrink callback, then splices skipped objects back into the original LRU.

## Dependencies

- Linux core APIs: IDR, kref, shmem/tmpfs, folios, VM/VMA management, `uaccess`, files, mounts, ww mutexes, dma-reservation fences, and memory allocation helpers.
- DRM core headers: `drm_device`, `drm_drv`, `drm_file`, `drm_gem`, `drm_managed`, `drm_print`, and `drm_vma_manager`.
- Driver-provided `struct drm_gem_object_funcs` callbacks control object-specific free, open, close, mmap, vmap, vunmap, evict, and debug-print behavior.
- PRIME and dma-buf integration appears through imported-object checks, reservation objects, and per-file PRIME handle removal.

## Integration Points

- DRM drivers use these helpers from `dumb_create`, `dumb_map_offset`, PRIME import/export, mmap file operations, object creation, and object destruction callbacks.
- Userspace-visible ioctl paths include GEM close, flink, open, and change-handle operations.
- Specialized helpers in this work item build on this core: DMA and shmem helpers create objects and handles; framebuffer helpers look up GEM handles; TTM and VRAM helpers provide object funcs; atomic helpers consume framebuffer GEM objects and reservation fences.
- The VMA offset manager is the bridge between DRM fake mmap offsets and later `mmap(2)` calls.
- The LRU helpers are meant for driver shrinkers that reclaim GEM backing storage under memory pressure.

## Risks

- Handle publication is race-sensitive because IDR allocation, VMA-node permission, driver `open`, and final `idr_replace()` must remain ordered with handle deletion.
- Global flink names are legacy but still security-sensitive because they expose cross-file object lookup through `object_name_idr`.
- mmap lookup must reject zero-refcount objects and unauthorized files; mistakes can produce use-after-free or cross-client memory exposure.
- `drm_gem_get_pages()` pins entire shmem objects and manipulates unevictable state; incorrect pairing with `drm_gem_put_pages()` leaks pinned memory or loses dirty/accessed state.
- Reservation locking has ww-mutex retry requirements. Skipping the slow-path retry on `-EDEADLK` can deadlock multi-buffer submissions.
- LRU scanning intentionally drops the LRU lock while operating on live objects. Drivers must remove successfully reclaimed objects from the LRU or the warnings indicate accounting drift.

## Test/Build Signals

- Build signal: successful compilation of DRM core and helpers that reference exported symbols such as `drm_gem_object_init`, `drm_gem_mmap`, `drm_gem_handle_create`, and `drm_gem_lru_scan`.
- Runtime signal: dumb-buffer create/map/mmap/close exercises handle creation, fake mmap offsets, VMA permissions, and handle teardown.
- PRIME/flink signal: GEM open/flink/close ioctls and dma-buf import/export paths validate object naming, handle references, and imported-object restrictions.
- Memory signal: shmem-backed drivers exercising vmap, page pinning, mmap faults, and shrinker eviction validate `drm_gem_get_pages()`, `drm_gem_put_pages()`, and LRU scan semantics.
- Debug signal: `drm_gem_print_info()` output should show coherent name, refcount, VMA start, size, imported state, and driver-specific fields.
