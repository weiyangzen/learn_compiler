# Research: sources/linux/drivers/gpu/drm/v3d/v3d_fence.c

## Purpose
Creates V3D DMA fences and supplies fence operation names for queue timelines.

## Important APIs and Data Structures
`v3d_fence_create()` allocates `struct v3d_fence`, initializes a DMA fence on a queue's fence context and sequence number, and returns the base fence. `v3d_fence_ops` provides driver and timeline name callbacks.

## Control Flow
Fence creation increments the selected queue's sequence number under its spinlock, initializes the fence, and hands it to callers. Name callbacks report `v3d` as driver and the queue name as timeline.

## Dependencies
Depends on `v3d_drv.h`, DMA fence core types, and queue state initialized elsewhere.

## Integration Points
Used by job submission and IRQ signaling paths. `v3d_irq.c` signals active job IRQ fences when hardware completion interrupts arrive.

## Risks
Queue context and sequence state must be initialized before fence creation. Incorrect queue selection would mix timelines and break synchronization.

## Test and Build Signals
Signals include fence creation during job submission, correct timeline names in diagnostics, and fence signaling through IRQ completion.
