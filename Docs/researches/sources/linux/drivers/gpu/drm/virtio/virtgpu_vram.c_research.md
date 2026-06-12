# Research: sources/linux/drivers/gpu/drm/virtio/virtgpu_vram.c

## Purpose
Implements host-visible VRAM-backed virtio-gpu GEM objects for blob resources. It handles object freeing, mmap into host-visible aperture space, dma-buf export mapping, host-visible address allocation, map command submission, and object creation.

## Important APIs/Data Structures
The file defines `virtio_gpu_vram_funcs`, `virtio_gpu_is_vram`, `virtio_gpu_vram_map_dma_buf`, `virtio_gpu_vram_unmap_dma_buf`, and `virtio_gpu_vram_create`. `struct virtio_gpu_object_vram` extends `struct virtio_gpu_object` with a DRM MM node, map state, and map cache information. `vgdev->host_visible_mm`, `host_visible_lock`, and `host_visible_region.addr` are used to reserve and translate host-visible offsets.

## Control Flow
Creation allocates a VRAM object, installs GEM funcs, page-aligns size, initializes a private GEM object, creates an mmap offset, assigns a resource id, sends a blob create command, and optionally maps the blob into the host-visible aperture. Mapping inserts a DRM MM node, wraps the GEM object in an object array, computes the device offset relative to the host-visible region, and sends `virtio_gpu_cmd_map`; failures remove the node and release the array. `mmap` waits for async map completion, validates the mappable flag, cache mode, and bounds, then remaps the physical aperture with adjusted protections.

## Dependencies
Depends on DRM GEM object functions, DRM MM allocation, virtio-gpu blob commands from `virtgpu_vq.c`, DMA resource mapping, scatter-gather tables, virtio device detection, wait queues, and cache-mode protocol values.

## Integration Points
The object funcs plug into GEM open/close/free/mmap/export behavior. `virtio_gpu_cmd_map` and its response callback in `virtgpu_vq.c` drive map state used by `mmap`. dma-buf mapping supports direct host-visible mapping for mappable blobs and a stub table for virtio UUID-based sharing when the importing device is virtio-capable.

## Risks
`virtio_gpu_vram_free` returns after sending unmap/unref for created resources, so cleanup is asynchronous and relies on command completion. `mmap` depends on map state transitioning out of `STATE_INITIALIZING`; host failures turn into `-EINVAL`. Bounds checks must correctly account for fake GEM mmap offsets and page shifting. dma-buf export for non-mappable objects only works when UUID export is supported and the importer is virtio.

## Test/Build Signals
No local build was run. Build coverage comes through the virtio-gpu driver when host-visible/blob support references these helpers. Runtime verification signals include successful blob map responses, mmap success, dma-buf import/export behavior, and absence of DRM MM leaks on create/map failures.
