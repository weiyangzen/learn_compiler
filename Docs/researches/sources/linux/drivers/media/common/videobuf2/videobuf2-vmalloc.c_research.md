# Research: sources/linux/drivers/media/common/videobuf2/videobuf2-vmalloc.c

## Purpose
`videobuf2-vmalloc.c` implements a vb2 memory backend backed by virtually contiguous kernel memory. It is suitable for CPU-oriented buffering and DVB mmap support where kernel virtual access is required, while still supporting USERPTR, mmap, and DMABUF import/export when DMA support is available.

## Important APIs/Data Structures
- `struct vb2_vmalloc_buf` stores the virtual address, optional frame vector, DMA direction, size, mmap refcount handler, and imported dma-buf pointer.
- `const struct vb2_mem_ops vb2_vmalloc_memops` exports `alloc`, `put`, `get_userptr`, `put_userptr`, optional `get_dmabuf`, `map_dmabuf`, `unmap_dmabuf`, `attach_dmabuf`, `detach_dmabuf`, `vaddr`, `mmap`, and `num_users`.
- Under `CONFIG_HAS_DMA`, `struct vb2_vmalloc_attachment` and `vb2_vmalloc_dmabuf_ops` provide export attachment, SG mapping, vmap, mmap, and release operations.

## Control Flow
- MMAP allocation uses `vb2_vmalloc_alloc()` to allocate a private object and `vmalloc_user()` memory, initialize DMA direction and VMA refcount handler, and set the initial refcount.
- `vb2_vmalloc_put()` releases `vaddr` with `vfree()` and frees the object when the refcount reaches zero.
- USERPTR import pins the userspace range with `vb2_create_framevec()`. Page-backed vectors are mapped with `vm_map_ram`; physically contiguous PFN-only vectors are mapped with `ioremap`. The returned `vaddr` includes the original page offset.
- USERPTR release unmaps `vm_map_ram` or `ioremap`, dirty-marks pages for capture/bidirectional directions, destroys the frame vector, and frees the private object.
- `vb2_vmalloc_vaddr()` returns the CPU virtual address and logs an error if the plane is not mapped.
- `vb2_vmalloc_mmap()` remaps vmalloc memory into userspace with `remap_vmalloc_range`, marks the VMA non-expandable, and installs `vb2_common_vm_ops` for lifetime tracking.
- DMABUF export, when `CONFIG_HAS_DMA`, converts each vmalloc page to an SG entry through `vmalloc_to_page`, maps per attachment direction, supports vmap/mmap, and drops the vb2 refcount on release.
- DMABUF import stores the dma-buf pointer, maps it to a kernel virtual address with `dma_buf_vmap_unlocked` on queue, and unmaps on unmap/detach.

## Dependencies
- Uses Linux I/O mapping, module, mm, refcount, scheduler, slab, vmalloc, DMA-BUF, SG, and DMA mapping APIs.
- Depends on `<media/videobuf2-v4l2.h>`, `<media/videobuf2-vmalloc.h>`, and `<media/videobuf2-memops.h>`.
- Uses `vb2_common_vm_ops` and frame-vector helpers from `videobuf2-memops.c`.
- Imports the DMA_BUF namespace.

## Integration Points
- Drivers or helpers select this backend by assigning `q->mem_ops = &vb2_vmalloc_memops`.
- DVB mmap support selects this backend through `CONFIG_DVB_MMAP` in the DVB Kconfig.
- `videobuf2-core.c` uses this backend for file-I/O emulation when `mem_ops->vaddr` is required.
- V4L2 EXPBUF can export vmalloc-backed buffers as dma-bufs on systems with DMA support.

## Risks
- vmalloc memory is virtually contiguous, not physically contiguous; devices needing direct contiguous DMA should not use this backend.
- USERPTR PFN-only mappings are accepted only when physically contiguous enough for `ioremap`; otherwise import fails.
- The code adjusts `buf->vaddr` by page offset for USERPTR, so release must mask to page boundary before `vm_unmap_ram`.
- DMABUF export depends on `vmalloc_to_page()` for every page; sparse or invalid vmalloc areas fail attachment.
- Imported DMABUF handling is vmap-based and CPU-oriented; it does not expose a DMA SG cookie to drivers.
- `remap_vmalloc_range()` only applies to vmalloc-allocated buffers, so mmap paths must not be called on incompatible private objects.

## Test/Build Signals
- Build signals include exported `vb2_vmalloc_memops`, optional `get_dmabuf` under `CONFIG_HAS_DMA`, and successful `CONFIG_DVB_MMAP` selection of `VIDEOBUF2_VMALLOC`.
- Runtime tests should cover vmalloc allocation/free, mmap lifetime refcounts, USERPTR page-backed and PFN-backed imports, dirty marking on capture release, DMABUF export/import vmap, and file-I/O read paths requiring `vaddr`.
- Failure signals include vmalloc allocation failure, `Address of an unallocated plane requested`, `vmalloc_to_page` attachment failure, and remap errors.
