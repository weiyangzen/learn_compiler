# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_userq_fence.h

## Purpose
`amdgpu_userq_fence.h` declares the fence objects and public entry points used to synchronize AMDGPU user mode queues with dma-fence, DRM syncobj, and GPU-visible seq64 memory.

## Important APIs/Data Structures
- `struct amdgpu_userq_fence` wraps `struct dma_fence` and stores the queue fence driver, a list link, lock, and an array of external fence-driver references returned by wait ioctl.
- `struct amdgpu_userq_fence_driver` stores kref lifetime, seq64 VA/GPU/CPU addresses, dma-fence context, fence list lock/list, owning AMDGPU device, and timeline name.
- Public functions cover driver get/put/alloc/free/process/destroy, forced completion, and the signal/wait ioctls.

## Control Flow
The header supports a two-layer design: queues own a fence driver with seq64 memory, while individual fences represent sequence values on that driver. Signal ioctl creates fences and process/force-completion paths advance or cancel them. Wait ioctl exports dependency fence information by referencing the producing fence drivers.

## Dependencies
It includes Linux types and `amdgpu_userq.h`, which supplies `struct amdgpu_usermode_queue`. It depends on `dma_fence`, `kref`, list heads, spinlocks, and AMDGPU device declarations through included AMDGPU headers in implementation files.

## Integration Points
The declarations are consumed by user queue core code, fence IRQ handling, queue destruction, hang detection, reset flows, and DRM ioctls. `amdgpu_userq_fence_driver_force_completion` is a reset/teardown integration point for unblocking outstanding waits.

## Risks
Because the structs expose embedded locks and lists, callers must respect the implementation's locking rules. Fence driver references are shared across queues via wait ioctl, so missing `get` or `put` calls can leak seq64 memory or free it too early. The header also has a transitive include relationship with `amdgpu_userq.h`, so cycles must remain compile-safe.

## Test/Build Signals
Build coverage comes from `amdgpu_userq_fence.c` and any user queue users. Runtime validation should cover signal/wait ioctls, forced completion during reset, queue destruction with outstanding fences, and timeline names visible through dma-fence debugging.
