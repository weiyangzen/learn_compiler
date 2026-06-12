# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_eviction_fence.c

## Purpose
This file implements per-file eviction fences used to suspend and resume user queues when buffer objects need eviction or validation. The fence integrates with DMA reservation objects so memory management can wait on or trigger user-queue eviction.

## Important APIs and Data Structures
The main APIs are `amdgpu_evf_mgr_init()`, `amdgpu_evf_mgr_rearm()`, `amdgpu_evf_mgr_attach_fence()`, `amdgpu_evf_mgr_detach_fence()`, `amdgpu_evf_mgr_shutdown()`, `amdgpu_evf_mgr_flush_suspend()`, and `amdgpu_evf_mgr_fini()`. It implements `dma_fence_ops` for `struct amdgpu_eviction_fence` and manages `struct amdgpu_eviction_fence_mgr`.

## Control Flow
Initialization allocates a fence context, starts with a stub fence, and initializes suspend work. Rearming creates a new unsignaled eviction fence, swaps it into the manager, and attaches it to all locked GEM objects. When signaling is enabled on an eviction fence, work is scheduled; the worker locks the user queue manager, gets the current fence, evicts queues, signals the fence, and schedules resume work unless shutdown is active. Detach replaces manager-context fences on a BO with a stub.

## Dependencies
The code depends on DMA fences, DMA reservations, TTM validation, DRM exec locked-object iteration, AMDGPU BO placement, AMDGPU file-private/user-queue management, workqueues, mutexes, and current task naming.

## Integration Points
`amdgpu_gem_object_open()` attaches eviction fences to BOs newly associated with a file VM. `amdgpu_gem_object_close()` detaches them. `amdgpu_drm_release()` shuts down and flushes the manager before destroying user queues.

## Risks
Ordering with `userq_mutex` is critical: the worker must signal while holding the lock so queues are resumed before the next fence is issued. Shutdown races are handled by setting `shutdown` then flushing work; missing that sequence can schedule resume after teardown. Validation inside attach can fail, leaving BOs without bookkeeping fences.

## Test and Build Signals
Build coverage requires user queue and GEM/TTM paths. Runtime signals include clean process exit, queue eviction/resume under memory pressure, no dangling work on DRM file release, and reservation-object fences disappearing after close or detach.
