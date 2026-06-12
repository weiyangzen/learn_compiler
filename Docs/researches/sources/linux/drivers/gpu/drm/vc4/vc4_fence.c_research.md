# Research: sources/linux/drivers/gpu/drm/vc4/vc4_fence.c

## Purpose

`vc4_fence.c` supplies the `dma_fence_ops` implementation for VC4 Gen4 V3D job fences. These fences let GEM command submission expose completion synchronization through reservation objects and syncobjs while using the driver's monotonically increasing job sequence numbers.

## Important APIs and Data Structures

- `struct vc4_fence`, defined in `vc4_drv.h`, embeds `struct dma_fence`, stores a DRM device pointer, and records the VC4 job sequence number that will signal it.
- `vc4_fence_ops` exports `.get_driver_name`, `.get_timeline_name`, and `.signaled`.
- `vc4_fence_signaled()` compares `vc4->finished_seqno` with the fence sequence number.

## Control Flow

Fences are allocated and initialized in `vc4_gem.c` during queue submission with `dma_fence_init()` and `vc4_fence_ops`. The signaled callback is invoked by DMA fence users to determine whether the job completed. It converts the base fence to `vc4_fence`, finds the private device, and returns true once the global completed sequence number has reached the fence's sequence number.

## Dependencies

The file depends only on `vc4_drv.h` for the private fence structure, device conversion helpers, and the external declaration. It relies on `vc4_gem.c` and IRQ handling code to advance `finished_seqno` and actively call `dma_fence_signal()` when jobs complete or are force-completed.

## Integration Points

- `vc4_queue_submit()` initializes fences with `vc4_fence_ops` and the VC4 DMA fence context.
- `vc4_attach_fences()` places the fence into BO reservation objects for read and write dependencies.
- Syncobj output replacement uses the same fence pointer to expose completion to userspace.
- Wait paths and async page flips may observe these fences through DMA reservation APIs.

## Risks

The signaled test is only as accurate as `finished_seqno`; any missed completion update or reset path bug can leave fences unsignaled. The fence lock passed at initialization is `vc4->job_lock`, so callers must respect locking assumptions in GEM scheduling. This ops table does not define release, wait, or enable-signaling callbacks, so it relies on core defaults and explicit signaling by the GEM code.

## Test and Build Signals

Build signals are simple: `vc4_fence_ops` must match the kernel `dma_fence_ops` layout and be visible to `vc4_gem.c`. Runtime signals include syncobj waits completing, reservation-object waits on submitted BOs finishing, and debug/tracing showing `finished_seqno` advancing past fence sequence numbers.
