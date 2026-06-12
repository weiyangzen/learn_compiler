# Research: sources/linux/drivers/gpu/drm/vgem/vgem_fence.c

## Purpose
Implements VGEM dma-fence creation, attachment to GEM reservation objects, explicit signaling, timeout signaling, and per-file fence cleanup.

## Important APIs/Data Structures
`struct vgem_fence` embeds `struct dma_fence`, a spinlock, and a timeout timer. `vgem_fence_ops` names the driver/timeline and releases timers. `vgem_fence_attach_ioctl()` and `vgem_fence_signal_ioctl()` implement the UAPI.

## Control Flow
Attach validates flags/padding, looks up the GEM object, creates a timed fence, checks reservation conflicts, reserves/adds the fence as read or write usage, then stores it in the per-file IDR and returns a fence id. Signal removes the IDR entry, reports timeout if already signaled, signals the fence, and drops its reference. Close signals and releases all remaining fences.

## Dependencies
Uses dma-buf reservation objects, dma-fence core, DRM file/GEM lookup, timers, IDR, and `vgem_drv.h`.

## Integration Points
Exposes synchronization to dma-buf consumers through the GEM object's reservation object. The core VGEM driver wires the ioctls and per-file lifecycle.

## Risks
Fence timeout is fixed at 10 seconds to prevent hangs; slow tests may observe `-ETIMEDOUT`. Reservation conflict checks happen before adding fences and depend on correct usage selection.

## Test/Build Signals
Tests should attach read/write fences, verify conflict `-EBUSY`, signal fences, observe timeout behavior, and confirm close releases pending fences.
