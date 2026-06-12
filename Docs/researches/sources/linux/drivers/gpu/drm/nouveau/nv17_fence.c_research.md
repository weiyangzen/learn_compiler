# Research: sources/linux/drivers/gpu/drm/nouveau/nv17_fence.c

## Purpose
Adds NV17 semaphore-based cross-channel synchronization on top of the NV10 fence backend.

## Important APIs/data structures
Exports `nv17_fence_sync()`, `nv17_fence_resume()`, and `nv17_fence_create()`. Uses `nv10_fence_priv`, `nv10_fence_chan`, a one-page VRAM BO, and a per-channel DMA semaphore object named `fenceCtxDma`.

## Control flow
Sync locks the previous client's mutex, allocates two sequence values under a spinlock, pushes acquire/release semaphore commands on the previous channel, then pushes matching acquire/release commands on the target channel. Context creation binds the shared VRAM BO as `NV_DMA_FROM_MEMORY`; resume writes the current sequence back to BO offset zero.

## Dependencies
Depends on NV10 emit/read helpers, Nouveau BO allocation/mapping, NVIF object construction, DMA object class `cl0002`, and NV176E push methods.

## Integration points
Used by chipset selection for hardware that supports NV17 semaphores. It shares destructor/context delete behavior with `nv10_fence.c`.

## Risks
`mutex_trylock()` can return `-EBUSY`, so sync users must retry or degrade. Sequence arithmetic and BO contents must survive suspend/resume. Failed semaphore object construction must unwind the partially created channel context.

## Test/build signals
Tests should cover inter-channel fence waits, suspend/resume sequence restoration, BO allocation failure cleanup, and sync under client mutex contention.
