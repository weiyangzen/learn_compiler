# Research: sources/linux/drivers/gpu/drm/virtio/virtgpu_prime.c

## Purpose
Implements virtio-gpu PRIME/dma-buf export and import, including virtio UUID export, VRAM mapping hooks, blob-backed dma-buf imports, and invalidation handling.

## Important APIs/Data Structures
`virtgpu_dmabuf_ops` wraps dma-buf operations with virtio UUID support. `virtio_gpu_resource_assign_uuid()` queues UUID assignment. `virtgpu_gem_prime_export()` exports GEM objects. `virtgpu_gem_prime_import()` imports external dma-bufs, using blob resources when supported.

## Control Flow
Export assigns a UUID for non-blob resources when supported or validates cross-device blob flags, then exports a virtio dma-buf and holds device/object refs. Import returns the original object for same-device dma-bufs, falls back to generic import without blob support, or allocates a private object, dynamically attaches the dma-buf, pins/maps it into virtio memory entries, and creates a guest blob resource. Invalidation detaches/unmaps with a fence.

## Dependencies
Uses DRM PRIME helpers, virtio DMA buffer APIs, dma-buf dynamic attachment, dma-resv, scatterlists, VRAM map/unmap declarations, and shared virtio-gpu object/command/fence APIs.

## Integration Points
Object funcs in `virtgpu_object.c` use this file for export. Plane prepare/cleanup uses `virtgpu_dma_buf_import_sgt()` for imported scanout objects.

## Risks
UUID state waits on the response waitqueue and can fail if host assignment fails. Imported object cleanup must detach, unmap, unpin, and drop dma-buf refs in the right order. `prime_import_sg_table` intentionally returns `-ENODEV`.

## Test/Build Signals
Tests should export/import same-device and foreign dma-bufs, validate UUID behavior, exercise blob import with invalidation, and scan out imported buffers.
