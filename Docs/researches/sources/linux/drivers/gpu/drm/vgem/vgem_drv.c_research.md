# Research: sources/linux/drivers/gpu/drm/vgem/vgem_drv.c

## Purpose
Implements VGEM, a non-hardware-backed DRM render driver that provides shmem GEM buffers for efficient buffer sharing by software renderers and display servers.

## Important APIs/Data Structures
`struct vgem_device` embeds `struct drm_device` and stores a faux device. `vgem_driver` advertises GEM/render features, shmem GEM ops, fence ioctls, open/postclose hooks, and custom GEM object creation. `vgem_gem_create_object()` creates write-combined shmem objects.

## Control Flow
Module init creates a faux device, opens a devres group, sets a 64-bit coherent DMA mask, allocates the DRM device, and registers it. Open allocates `struct vgem_file` and initializes fence state. Postclose tears down per-file fences. Module exit unregisters DRM, releases devres, and destroys the faux device.

## Dependencies
Uses faux device support, DRM core, DRM file/ioctl helpers, shmem GEM helpers, PRIME/dma-buf infrastructure, and `vgem_drv.h`.

## Integration Points
The ioctl table wires `VGEM_FENCE_ATTACH` and `VGEM_FENCE_SIGNAL` to `vgem_fence.c`. The driver is render-only and has no modeset path.

## Risks
The object creation path sets `map_wc` because VGEM lacks CPU access ioctls; changing cache behavior can break dma-buf sharing coherency. Device lifetime is global through `vgem_device`.

## Test/Build Signals
Runtime tests should open the render node, create GEM handles, export/import dma-bufs, and exercise fence attach/signal. Build depends on DRM shmem helper symbols.
