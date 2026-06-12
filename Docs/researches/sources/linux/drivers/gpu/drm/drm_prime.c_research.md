# Research: sources/linux/drivers/gpu/drm/drm_prime.c

## Purpose

This file implements DRM PRIME support for GEM objects, bridging DRM handles, dma-buf file descriptors, scatter-gather mappings, and import/export lifetime rules. It provides the generic helpers used by GEM drivers for PRIME fd-to-handle import, handle-to-fd export, dma-buf operations, sg-table conversion, and destruction of imported GEM objects.

## Important APIs/Data Structures

The per-file PRIME cache is represented by `struct drm_prime_file_private`, which owns two red-black trees keyed by dma-buf pointer and GEM handle. `struct drm_prime_member` is the local cache node tying a `struct dma_buf *` to a `uint32_t handle`.

Important exported APIs include `drm_gem_prime_fd_to_handle()`, `drm_gem_prime_handle_to_dmabuf()`, `drm_gem_prime_handle_to_fd()`, `drm_gem_dmabuf_export()`, `drm_gem_dmabuf_release()`, `drm_gem_prime_export()`, `drm_gem_prime_import()`, `drm_gem_prime_import_dev()`, `drm_prime_pages_to_sg()`, `drm_prime_get_contiguous_size()`, `drm_prime_sg_to_dma_addr_array()`, and `drm_prime_gem_destroy()`. The default dma-buf callbacks are collected in `drm_gem_prime_dmabuf_ops`.

## Control Flow

Import starts in `drm_gem_prime_fd_to_handle()`: get the dma-buf from the fd, lock the file's PRIME cache, reuse an existing handle if present, otherwise call the driver import hook or generic `drm_gem_prime_import()`, create a GEM handle, and cache the dma-buf-to-handle relation. Export starts in `drm_gem_prime_handle_to_dmabuf()`: look up the GEM object, reuse an existing per-file cache entry, re-export imported objects through their original dma-buf, reuse `obj->dma_buf`, or create a new dma-buf via object export/default export before caching it.

The dma-buf ops pin/unpin at attach/detach, build and DMA-map sg tables on map, unmap and free sg tables on unmap, forward vmap/vunmap to GEM helpers, and route mmap through either object-specific mmap or the driver's GEM mmap path. Import from foreign dma-buf attaches, maps the attachment, calls `gem_prime_import_sg_table`, and stores the import attachment/reservation object; self-import just references the original GEM object.

## Dependencies

The file depends on Linux dma-buf, scatterlist, DMA mapping, rbtrees, GEM object lifetime APIs, DRM file-private state, DRM VMA helpers, and driver hooks in `struct drm_driver` and `struct drm_gem_object_funcs`. It imports the `DMA_BUF` namespace.

## Integration Points

PRIME ioctls dispatch through `drm_prime_fd_to_handle_ioctl()` and `drm_prime_handle_to_fd_ioctl()`, either to driver overrides or the GEM helpers here. GEM drivers integrate by filling export/import hooks or using `drm_gem_prime_export()` and `drm_gem_prime_import()`. Object free paths must call `drm_prime_gem_destroy()` for objects imported through the generic import helper.

## Risks

Reference ownership is subtle: dma-buf, GEM object, device, file descriptor, and weak per-file cache references must stay balanced. The cache relies on cleanup when GEM handles are closed; stale cache nodes would break unique-handle guarantees. Generic import permanently pins mapped backing storage, which is appropriate for scanout but risky for large rendering workloads. Drivers without coherent or safely pinned backing storage cannot blindly use the default export helpers.

## Test/Build Signals

Build signals include exported PRIME symbols resolving for GEM drivers and the DMA_BUF namespace import. Runtime tests should cover fd-to-handle deduplication, handle-to-fd re-export, self-import, cache removal on handle close, mmap/vmap paths, sg-table mapping failures, and driver import/export hook failures. PRIME debug categories from `drm_print.c` can help observe failures.
