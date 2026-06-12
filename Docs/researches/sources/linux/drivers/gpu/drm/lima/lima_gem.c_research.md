# Research: sources/linux/drivers/gpu/drm/lima/lima_gem.c

## Purpose
This file implements Lima GEM buffer creation, heap-buffer growth, object lifecycle callbacks, per-file VM mapping hooks, submit synchronization, scheduler queueing, and GEM wait.

## Important APIs/Data Structures
`lima_heap_alloc` grows heap BO backing storage and optionally maps the new pages into a VM. `lima_gem_funcs` supplies GEM shmem object operations. Public APIs include `lima_gem_create_object`, `lima_gem_create_handle`, `lima_gem_get_info`, `lima_gem_submit`, and `lima_gem_wait`.

## Control Flow
Create handle allocates a shmem GEM object, forces DMA32 allocation, preallocates heap or normal pages, creates a DRM handle, and drops the allocation reference. Object open/close add/remove BOs from the file VM. Submit resolves all userspace BO handles, pins VM mappings by adding refs, locks reservations, initializes the scheduler task, imports explicit syncobj dependencies, adds implicit dependencies unless explicit sync is requested, queues the scheduler task, attaches the returned fence to BO reservations, updates output syncobj, drops refs, and unwinds on errors. Wait converts absolute timeout and waits on GEM DMA reservation.

## Dependencies
It depends on DRM file, syncobj, scheduler, GEM shmem, DMA reservation, shmem page APIs, scatter-gather DMA mapping, Lima VM, Lima scheduler task APIs, and UAPI submit flags.

## Integration Points
`lima_drv.c` calls these helpers from ioctls. GP recovery can call `lima_heap_alloc` to grow PLBU heap buffers. VM code maps BOs into GPU address space, and scheduler code owns task execution/fence completion.

## Risks
Heap BOs reject pin/vmap/mmap to avoid inconsistent growable backing. Submit casts an array of `struct lima_bo *` to `struct drm_gem_object **` for reservation locking, relying on embedded object layout compatibility. Error paths must balance VM refs, GEM refs, syncobj refs, and task cleanup.

## Test/Build Signals
Build validates GEM/shmem/scheduler API use. Runtime signals include GEM create/info, PRIME import, VM open/close mappings, implicit and explicit fence behavior, heap growth on GP out-of-memory, and wait ioctl timeout semantics.
