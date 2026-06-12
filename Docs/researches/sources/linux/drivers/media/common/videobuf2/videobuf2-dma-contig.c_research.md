# Research: sources/linux/drivers/media/common/videobuf2/videobuf2-dma-contig.c

## Purpose
`videobuf2-dma-contig.c` provides a videobuf2 memory backend for buffers that must appear contiguous in DMA address space. It supports MMAP allocations, USERPTR imports, DMABUF import/export, cache synchronization for non-coherent memory, mmap into userspace, and a helper to raise a device DMA max segment size.

## Important APIs/Data Structures
- The main private object is `struct vb2_dc_buf`, which stores the device, kernel address, size, DMA address/cookie, DMA attributes and direction, scatter-gather table, frame vector, mmap handler/refcount, DMABUF attachment, owning `vb2_buffer`, and non-coherent flag.
- `const struct vb2_mem_ops vb2_dma_contig_memops` is the exported backend. It implements `alloc`, `put`, `get_dmabuf`, `cookie`, `vaddr`, `mmap`, `get_userptr`, `put_userptr`, `prepare`, `finish`, `map_dmabuf`, `unmap_dmabuf`, `attach_dmabuf`, `detach_dmabuf`, and `num_users`.
- `struct vb2_dc_attachment` tracks a per-DMABUF-export attachment scatterlist and current DMA direction.
- `vb2_dma_contig_set_max_seg_size()` is exported for drivers that need the DMA API to merge mappings into a single DMA segment.

## Control Flow
- MMAP allocation enters through `vb2_dc_alloc()`. It allocates `vb2_dc_buf`, stores queue DMA attributes/direction, takes a device reference, then chooses coherent allocation (`dma_alloc_attrs`) or non-coherent allocation (`dma_alloc_noncontiguous`) based on `q->non_coherent_mem`.
- `vb2_dc_put()` decrements the mmap/export refcount and releases non-coherent mappings with `dma_free_noncontiguous` or coherent mappings with `dma_free_attrs`, also freeing any cached base scatterlist.
- `vb2_dc_prepare()` and `vb2_dc_finish()` perform cache maintenance only for non-coherent memory and only when queue/buffer cache-sync hints do not ask to skip it.
- `vb2_dc_mmap()` maps coherent or non-coherent DMA memory into the VMA, sets `VM_DONTEXPAND | VM_DONTDUMP`, and attaches `vb2_common_vm_ops` so userspace mappings hold buffer references.
- DMABUF export creates a base scatterlist through `dma_get_sgtable_attrs()` or reuses the non-coherent `dma_sgt`, then `vb2_dc_get_dmabuf()` exports it with `vb2_dc_dmabuf_ops` and increments the buffer refcount.
- USERPTR import (`vb2_dc_get_userptr`) validates DMA cache alignment, pins the userspace range with `vb2_create_framevec`, converts PFNs to pages if possible, maps pages through `dma_map_sgtable`, and verifies the resulting DMA mapping is contiguous enough. PFN-only physically contiguous ranges fall back to `dma_map_resource`.
- DMABUF import (`vb2_dc_attach_dmabuf`) attaches an external dma-buf to the device. `vb2_dc_map_dmabuf()` maps the attachment and rejects it if the DMA scatterlist does not provide a contiguous span at least as large as the requested plane.

## Dependencies
- Uses DMA-BUF, DMA mapping, scatterlist, highmem, refcount, scheduler, slab, and module APIs.
- Depends on `<media/videobuf2-v4l2.h>`, `<media/videobuf2-dma-contig.h>`, and `<media/videobuf2-memops.h>`.
- Shares mmap lifetime handling through `vb2_common_vm_ops` and USERPTR pin/unpin through `vb2_create_framevec`/`vb2_destroy_framevec`.
- Imports the DMA_BUF namespace.

## Integration Points
- `videobuf2-core.c` calls this file through `vb2_dma_contig_memops` when a driver configures `q->mem_ops` to the contiguous DMA backend.
- Drivers use `vb2_plane_cookie()` to retrieve the DMA address pointer returned by `vb2_dc_cookie()`.
- V4L2 export paths call `get_dmabuf`, and V4L2/DMX mmap paths ultimately call `vb2_dc_mmap`.
- Devices behind IOMMUs or with large shared buffers may call `vb2_dma_contig_set_max_seg_size()` before queue initialization.

## Risks
- Contiguity is an explicit invariant. USERPTR and DMABUF imports fail if the DMA mapping cannot provide one contiguous span, so device DMA parameters and IOMMU behavior are critical.
- USERPTR requires alignment to `dma_get_cache_alignment()`; unaligned userspace buffers are rejected.
- Non-coherent paths rely on correct prepare/finish ordering and cache-sync skip hints. Wrong hints can expose stale or dirty data to CPU or device.
- Export attachment code copies scatterlists and maps with `DMA_ATTR_SKIP_CPU_SYNC`; that assumes coherent memory does not need explicit cache maintenance.
- Vmap is optional and can fail for no-kernel-mapping DMA attrs, non-coherent vmap failures, or external dma-buf vmap failures.
- DMABUF detach warns if the buffer is still mapped; callers must follow map/unmap/detach ordering from vb2 core.

## Test/Build Signals
- Build success requires `VIDEOBUF2_DMA_CONTIG` users and DMA-BUF namespace availability.
- Runtime validation should cover MMAP allocation/mmap/free, non-coherent allocation with cache sync, DMABUF export/import, USERPTR alignment failures, USERPTR contiguous and non-contiguous mappings, and `vb2_dma_contig_set_max_seg_size()` on devices with `dma_parms`.
- Useful failure signals are `contiguous mapping is too small`, `contiguous chunk is too small`, `failed to map scatterlist`, and mmap remap errors.
