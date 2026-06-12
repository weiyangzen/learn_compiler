# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_dmabuf.c

## Purpose
`i915_gem_dmabuf.c` implements PRIME dma-buf export/import for i915 GEM objects. It provides dma-buf attachment mapping, CPU access synchronization, mmap/vmap support, export hooks, imported-object page management, and selftest inclusion.

## Important APIs/Data Structures
- Public PRIME APIs: `i915_gem_prime_export()` and `i915_gem_prime_import()`.
- dma-buf ops: `i915_dmabuf_ops` with attach/detach, map/unmap, mmap, vmap/vunmap, begin/end CPU access, and release callbacks.
- Imported-object ops: `i915_gem_object_dmabuf_ops` with get/put pages through dma-buf attachment mapping.
- Helper `dma_buf_to_obj()` treats `dma_buf->priv` as the exported `drm_gem_object`.

## Control Flow
Export fills `DEFINE_DMA_BUF_EXPORT_INFO`, invokes backend `dmabuf_export()` if present, shares the object's reservation object, and calls `drm_gem_dmabuf_export()`. Attach validates/migrates the object into system memory when needed and pins pages for external DMA mapping. Map creates a copy of the object's scatterlist and maps it for the attaching device.

Import first detects self-import from the same DRM device and returns a GEM object reference directly. Otherwise it size-checks, attaches to the external dma-buf, allocates a private i915 GEM object, sets import attachment/reservation object, initializes imported-object ops, and marks domains as coherent GTT.

CPU access paths lock with wound/wait context, pin pages, and move the object to CPU or GTT domain. Vmap/vunmap pin and flush a WB CPU mapping. Mmap uses GEM PRIME mmap for local-memory systems or the shmem file for system-memory objects.

## Dependencies
- Linux dma-buf, dma-resv, highmem, scatterlist, and CPU cache flush APIs.
- i915 GEM object, migration, page pinning, domain transition, and scatterlist helpers.
- Imports DMA_BUF namespace through `MODULE_IMPORT_NS("DMA_BUF")`.

## Integration Points
- PRIME export/import ioctls and DRM GEM dma-buf helpers.
- Object backends can veto or prepare export through `obj->ops->dmabuf_export`.
- Imported dma-bufs share the exporter reservation object, integrating synchronization with external devices.
- Selftests are included under `CONFIG_DRM_I915_SELFTEST`.

## Risks
- Exported LMEM objects must migrate to system memory for attach if the external device cannot access local memory; migration failures return `-EOPNOTSUPP` or backend errors.
- `i915_gem_map_dma_buf()` copies the sg_table and maps with `DMA_ATTR_SKIP_CPU_SYNC`; coherency relies on explicit begin/end CPU access and domain transitions.
- Imported objects may not have normal struct pages, so `wbinvd_on_all_cpus()` is used for some cache-bypass/non-LLC cases.
- Self-import behavior is special-cased and can be overridden by selftest `force_different_devices`.

## Test/Build Signals
- Selftests: `mock_dmabuf.c` and `i915_gem_dmabuf.c`.
- Runtime tests include PRIME import/export, mmap/vmap, CPU access synchronization, migration to system memory, and cross-device dma-buf sharing.
- Failures appear as attach/map errors, stale cache contents, or reservation synchronization issues.
