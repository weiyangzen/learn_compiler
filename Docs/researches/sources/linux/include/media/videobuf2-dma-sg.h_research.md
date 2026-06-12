# Research: sources/linux/include/media/videobuf2-dma-sg.h

## Purpose
This header exposes the scatter/gather DMA memory backend for videobuf2 queues. It is for devices that can consume an `sg_table` rather than requiring a single contiguous DMA address.

## Important APIs and Data Structures
`vb2_dma_sg_memops` is the exported `struct vb2_mem_ops` implementation. `vb2_dma_sg_plane_desc()` retrieves the allocator cookie for a plane and casts it to `struct sg_table *`, giving drivers the scatter/gather list needed for DMA programming.

## Control Flow
A driver selects this backend by assigning `q->mem_ops = &vb2_dma_sg_memops` before queue initialization. vb2 invokes the backend for MMAP, USERPTR, or DMABUF memory handling as applicable. When a buffer is queued to hardware, the driver calls `vb2_dma_sg_plane_desc()` for each plane and programs the device or DMA engine from the returned scatter/gather table.

## Dependencies
The header depends on `videobuf2-v4l2.h`, the generic vb2 core structures, and Linux scatterlist types available through included kernel headers. It relies on `vb2_plane_cookie()` to carry allocator-specific state.

## Integration Points
This backend is used by V4L2 drivers whose hardware accepts fragmented memory or whose DMA engine can walk scatterlists. It integrates with the same queue lifecycle as other vb2 memory allocators and with V4L2 ioctl/file-operation wrappers.

## Risks
The cookie cast is backend-specific; using the helper on non-SG buffers produces invalid data. Drivers must handle multi-segment limits, DMA direction, mapping lifetime, and cache synchronization according to the backend contract. Hardware that needs contiguous addressing should not use this path.

## Test and Build Signals
Build coverage requires videobuf2 and scatter/gather DMA support. Runtime signals include valid `sg_table` contents for each queued plane, correct handling of USERPTR and DMABUF imports, no DMA mapping leaks, and successful streaming with fragmented allocations.
