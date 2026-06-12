# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_eviction_fence.h

## Purpose
This header defines the eviction-fence objects and manager interface used by AMDGPU GEM and user-queue code. It provides the type bridge between generic `dma_fence` infrastructure and AMDGPU file-private queue eviction.

## Important APIs and Data Structures
`struct amdgpu_eviction_fence` embeds `struct dma_fence`, a spinlock, a manager pointer, and a task-derived timeline name. `struct amdgpu_eviction_fence_mgr` stores the active fence, context, sequence counter, suspend work item, and shutdown flag. `to_ev_fence()` converts from `dma_fence` to AMDGPU eviction-fence type. The header declares attach, rearm, detach, init, shutdown, flush, and fini functions.

## Control Flow
The header itself has no executable flow. Runtime users initialize a manager in file-private state, rearm it when BO sets change, attach/detach fences as GEM objects enter or leave VMs, and flush/finalize the manager during file teardown.

## Dependencies
It depends on DMA fences, atomic counters, spinlocks, workqueues, and forward-declared AMDGPU BO and DRM exec types supplied by including contexts.

## Integration Points
The manager is embedded in `struct amdgpu_fpriv` and is used from GEM object open/close and DRM file release. Its fences are stored in BO reservation objects as bookkeeping fences, tying user queue eviction to memory-management waits.

## Risks
Consumers must treat `ev_fence` as a reference-counted DMA fence and follow the implementation's lifetime rules. Replacing fences without detaching from BO reservations can leave stale waits. The shutdown flag is synchronization-sensitive because workqueue callbacks can still be queued from fence signaling.

## Test and Build Signals
Compilation verifies the header across GEM, user-queue, and eviction-fence implementation units. Runtime evidence is successful user queue eviction under BO movement and clean release without workqueue, reservation, or fence reference warnings.
