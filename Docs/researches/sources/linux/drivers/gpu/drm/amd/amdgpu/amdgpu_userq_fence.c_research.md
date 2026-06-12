# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_userq_fence.c

## Purpose
`amdgpu_userq_fence.c` implements dma-fence support for AMDGPU user mode queues. It allocates per-queue seq64 fence driver memory, creates fences tied to user queue write pointers, publishes fences to GEM reservations and DRM syncobjs, and lets userspace query GPU-visible fence addresses needed to wait from user queues.

## Important APIs/Data Structures
- `struct amdgpu_userq_fence_driver` owns seq64 VA/GPU/CPU addresses, dma-fence context, timeline name, refcount, and an ordered fence list.
- `struct amdgpu_userq_fence` embeds `dma_fence`, a fence lock, list link, primary fence driver pointer, and an array of referenced external fence drivers.
- `amdgpu_userq_fence_driver_alloc/free/get/put/destroy` manage fence-driver lifetime and seq64 allocation.
- `amdgpu_userq_fence_driver_process` reads seq64 RPTR state and signals all eligible fences.
- `amdgpu_userq_fence_driver_force_completion` cancels the last fence by writing its sequence to seq64 and processing the driver.
- `amdgpu_userq_signal_ioctl` creates a userq fence from the current queue WPTR, adds it to read/write BO reservations, and replaces syncobj fences.
- `amdgpu_userq_wait_ioctl` either counts dependency fences or returns userq fence VA/value pairs for dependencies.

## Control Flow
Fence driver allocation reserves seq64 memory and creates a dma-fence context. Signaling starts in `amdgpu_userq_signal_ioctl`: userspace-provided syncobj and BO handle arrays are copied, GEM objects are looked up, the target user queue is fetched, the queue WPTR BO is mapped to read the sequence, a fence is allocated/initialized, and BO reservations plus syncobjs are updated. Waiting starts in `amdgpu_userq_wait_ioctl`: if `num_fences` is zero, dependencies are counted; otherwise syncobj and BO dependency fences are gathered, deduplicated, non-userq fences are waited on in-kernel, and userq fences are converted into GPU VA/value records.

## Dependencies
This file depends on DRM syncobj APIs, DRM exec locking, GEM object lookup, dma-resv fences, dma-fence unwrap/dedup helpers, xarray allocation, `amdgpu_seq64_alloc/free`, AMDGPU BO/VM mapping helpers, and user queue manager locking from `amdgpu_userq.h`.

## Integration Points
The file connects user queues to normal DRM synchronization by publishing `amdgpu_userq_fence` into BO reservations and syncobjs. It also feeds user queue wait queues with fence-driver references through `waitq->fence_drv_xa`, allowing userspace to wait on GPU-visible seq64 values. Hang detection observes `userq->last_fence`.

## Risks
The fence list processing path assumes fences are ordered by seqno; incorrect insertion or seq64 reads would miss or prematurely signal fences. `fence_drv_xa` ownership transfer is subtle: wait ioctl stores references that are released by later fences or queue destruction. Error paths in ioctl setup must release syncobjs, GEM objects, queue references, and fences exactly once. WPTR BO mapping uses VM lookup and BO reservation, so invalid VA or races with unmap can return errors.

## Test/Build Signals
Compile signals include dma-fence ops signature, xarray, DRM exec, and syncobj API compatibility. Runtime signals include successful userq signal/wait ioctls, correct `num_fences` count-only behavior, BO reservation fence visibility, syncobj replacement, cancellation during queue destruction/reset, and absence of fence reference leaks under repeated wait calls.
