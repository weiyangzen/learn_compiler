# Research: sources/linux/drivers/gpu/drm/radeon/radeon_sa.c

## Purpose
- Implements Radeon suballocated buffer management on top of a single pinned BO.
- Supplies small GPU-visible allocations used by transient ring resources such as semaphores.
- Wraps DRM suballocation helpers with Radeon BO creation, pinning, mapping, suspend, and debug output.

## Important APIs/Data Structures
- `radeon_sa_bo_manager_init()` creates the backing BO and initializes `drm_suballoc_manager`.
- `radeon_sa_bo_manager_start()` reserves, pins, and CPU-maps the manager BO, storing `gpu_addr` and `cpu_ptr`.
- `radeon_sa_bo_manager_suspend()` unmaps and unpins the backing BO for suspend paths.
- `radeon_sa_bo_new()` and `radeon_sa_bo_free()` allocate/free `struct drm_suballoc` ranges, optionally fence-protected.
- `struct radeon_sa_manager` carries the backing `bo`, allocation `domain`, `gpu_addr`, `cpu_ptr`, and embedded `base` suballocator.

## Control Flow
- Manager setup creates a BO of the requested size and alignment, then initializes the suballocator with the same logical address space.
- Start pins the BO into the requested GPU domain and maps it for CPU initialization of small objects.
- Allocation delegates to `drm_suballoc_new()` without blocking and returns an error pointer value as a negative errno.
- Free attaches the supplied Radeon fence's DMA fence to the suballocation so storage can be recycled only after GPU use completes.
- Fini tears down the suballocator first and releases the backing BO reference.

## Dependencies
- Depends on `radeon.h` for Radeon BO helpers and `struct radeon_sa_manager`.
- Depends on DRM suballocation primitives for allocation policy and fence-delayed frees.
- Debug output depends on `drm_printer` and `drm_suballoc_dump_debug_info()` under `CONFIG_DEBUG_FS`.

## Integration Points
- `radeon_semaphore_create()` allocates 8-byte semaphore storage from `rdev->ring_tmp_bo`.
- Ring and synchronization code relies on manager start having produced valid CPU and GPU addresses.
- Suspend/resume paths use manager suspend/start to preserve the BO object while changing its pin/map state.

## Risks
- Allocation is nonblocking in this wrapper; callers must handle `-ENOSPC` or other failures without assuming waits happen here.
- Freeing without a fence immediately recycles storage and is only safe when no GPU command can still reference it.
- Start and suspend assume exclusive BO reserve/unreserve sequencing; leaks in error paths can leave the manager unpinned or unmapped unexpectedly.
- The manager does not itself serialize allocation calls; callers rely on surrounding subsystem locking.

## Test/Build Signals
- Build success checks compatibility with DRM suballocation and Radeon BO APIs.
- Runtime signals include successful semaphore creation/freeing, clean suspend/resume, and meaningful debugfs allocator dumps without overlapping live ranges.
