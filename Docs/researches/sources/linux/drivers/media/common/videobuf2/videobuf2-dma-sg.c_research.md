# Research: sources/linux/drivers/media/common/videobuf2/videobuf2-dma-sg.c

## Purpose
`videobuf2-dma-sg.c` implements the videobuf2 scatter/gather DMA memory backend. Unlike the contiguous backend, it allocates and imports buffers as page lists mapped into scatter-gather tables, making it suitable for devices that can DMA through SG lists.

## Important APIs/Data Structures
- `struct vb2_dma_sg_buf` stores the device, optional kernel virtual mapping, allocated/imported pages, frame vector, userspace offset, DMA direction, owned SG table, active DMA SG table pointer, size, page count, mmap refcount handler, DMABUF attachment, and owning vb2 buffer.
- `const struct vb2_mem_ops vb2_dma_sg_memops` exports allocator callbacks for MMAP, USERPTR, DMABUF import/export, vaddr, mmap, cache prepare/finish, cookie, and refcount queries.
- `struct vb2_dma_sg_attachment` tracks per-export attachment SG table copies and DMA direction.
- The backend cookie returned to drivers is `buf->dma_sgt`, letting drivers consume the mapped scatterlist.

## Control Flow
- MMAP allocation starts in `vb2_dma_sg_alloc()`. It allocates `struct vb2_dma_sg_buf`, builds a page pointer array, allocates pages through `vb2_dma_sg_alloc_compacted()`, creates an SG table from pages, takes a device reference, maps the SG table for DMA with `DMA_ATTR_SKIP_CPU_SYNC`, sets the mmap refcount handler, and returns private memory.
- `vb2_dma_sg_alloc_compacted()` tries higher-order allocations first and splits pages, falling back to smaller orders until the requested page count is satisfied or allocation fails.
- `vb2_dma_sg_put()` unmaps DMA, unmaps any kernel vmap, frees the SG table and pages, drops the device reference, and frees the private object after the refcount reaches zero.
- `prepare` and `finish` synchronize the active SG table for device or CPU unless the buffer skip-cache-sync hints are set.
- USERPTR import pins a userspace range with `vb2_create_framevec`, obtains pages, builds an SG table with the userspace offset, and maps it for DMA. Release unmaps the SG table, dirty-marks pages for device-to-CPU directions, destroys the frame vector, and frees the object.
- Kernel virtual access is lazy. `vb2_dma_sg_vaddr()` vmaps internal/userptr pages with `vm_map_ram` or vmaps imported dma-bufs with `dma_buf_vmap_unlocked`, then adds the USERPTR offset.
- DMABUF export copies the SG table per attachment, maps/unmaps it per client direction, performs begin/end CPU cache sync, supports vmap/mmap, and releases by dropping the vb2 buffer refcount.
- DMABUF import attaches an external dma-buf, maps the attachment on queue, stores the imported SG table in `dma_sgt`, and unmaps/detaches during cleanup.

## Dependencies
- Uses Linux page allocation, scatterlist, DMA mapping, vmalloc/vmap, refcount, module, and scheduler APIs.
- Depends on `<media/videobuf2-v4l2.h>`, `<media/videobuf2-memops.h>`, and `<media/videobuf2-dma-sg.h>`.
- Shares USERPTR frame-vector helpers and common mmap refcount ops with `videobuf2-memops.c`.
- Imports the DMA_BUF namespace.

## Integration Points
- `videobuf2-core.c` invokes this backend through `q->mem_ops` when drivers configure `vb2_dma_sg_memops`.
- Drivers typically retrieve the SG table with `vb2_plane_cookie()` and program hardware from that scatterlist.
- V4L2 MMAP and EXPBUF operations use this backend's `mmap` and `get_dmabuf`; DMABUF queueing uses attach/map/unmap/detach callbacks.
- Cache-hint flags set by `videobuf2-v4l2.c` directly affect `prepare` and `finish`.

## Risks
- The backend ignores queue DMA attributes because it allocates with the page allocator; drivers expecting attributes such as no-kernel-mapping cannot rely on them here.
- Higher-order allocation fallback reduces allocation failure risk but still may fail under fragmentation or large buffer sizes.
- USERPTR import requires page-backed frame vectors; PFN-only mappings are not accepted here.
- Lazy vmap state must be unwound in all put/unmap paths. A missing unmap can leak virtual address space.
- Cache synchronization is required for non-coherent systems; incorrect skip hints or mismatched DMA direction can corrupt buffer contents.
- DMABUF import/export direction changes remap SG tables; stale attachment direction handling can produce mapping errors.

## Test/Build Signals
- Build signals are successful export of `vb2_dma_sg_memops` and DMA_BUF namespace import.
- Runtime coverage should include MMAP allocation/free with fragmented memory, USERPTR import and dirty marking, `vb2_plane_cookie()` SG-table access, mmap, DMABUF export/import, repeated map direction changes, and cache hint behavior.
- Useful failure signals include page allocation failure, `failed to map scatterlist`, `Error getting dmabuf scatterlist`, and mmap remap errors.
