# Research: sources/linux/drivers/gpu/drm/omapdrm/omap_gem_dmabuf.c

## Purpose
Implements dma-buf/PRIME export and import for OMAP GEM objects, allowing buffers to be shared with other DRM or DMA-capable devices.

## Important APIs/data structures
- `omap_dmabuf_ops` supplies `map_dma_buf`, `unmap_dma_buf`, `release`, `begin_cpu_access`, `end_cpu_access`, and `mmap`.
- Export entry point: `omap_gem_prime_export()`.
- Import entry point: `omap_gem_prime_import()`.
- Uses `omap_gem_get_sg()`, `omap_gem_put_sg()`, `omap_gem_get_pages()`, `omap_gem_put_pages()`, `omap_gem_mmap_size()`, and `omap_gem_new_dmabuf()`.

## Control flow
- Export prepares `DEFINE_DMA_BUF_EXPORT_INFO`, sizes the dma-buf according to the GEM mmap size, shares the GEM reservation object, and delegates to `drm_gem_dmabuf_export()`.
- Attachment mapping asks the OMAP GEM object for an SG table and unmapping releases it through the paired OMAP helper.
- CPU access rejects tiled buffers because no de-tiled CPU view is implemented, then ensures non-tiled backing pages are available.
- dma-buf mmap maps the GEM object with its OMAP-specific virtual size.
- Import short-circuits self-import from the same DRM device by taking a GEM reference. Otherwise it attaches to the external dma-buf, maps it for `DMA_TO_DEVICE`, wraps the SG table as an OMAP GEM object, and stores the attachment in `obj->import_attach`.

## Dependencies
Uses Linux dma-buf, highmem include coverage, DRM PRIME helpers, and OMAP GEM helpers declared in `omap_drv.h`/`omap_gem.h`. It imports the `DMA_BUF` namespace.

## Integration points
DRM core reaches `omap_gem_prime_export()` through the GEM object function table in `omap_gem.c`. Driver PRIME import hooks call `omap_gem_prime_import()` to convert foreign dma-bufs into scanout-capable OMAP GEM objects. mmap and CPU-access paths integrate with generic dma-buf users.

## Risks
Tiled buffers cannot be CPU-accessed through dma-buf, returning `-ENOMEM`, which may surprise generic clients. Import cleanup must unmap, detach, and drop the dma-buf reference on every failure path. SG-table lifetime is tied to OMAP GEM pinning, so mismatched map/unmap calls can leak pins. Self-import only works when the dma-buf was exported with this exact ops table and belongs to the same DRM device.

## Test/build signals
Build requires dma-buf and DRM PRIME support. Useful runtime signals include successful same-device self-import, foreign dma-buf import with contiguous and non-contiguous SG tables, dma-buf mmap, SG map/unmap pairing, and expected failure for tiled begin-CPU-access.
