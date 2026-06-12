# Research: sources/linux/include/media/videobuf2-dma-contig.h

## Purpose
This header exposes the contiguous-DMA memory backend for videobuf2 queues. It lets drivers select allocator operations that provide physically contiguous or DMA-contiguous buffers and retrieve a DMA address cookie for each plane.

## Important APIs and Data Structures
`vb2_dma_contig_memops` is the exported `struct vb2_mem_ops` implementation for contiguous DMA allocation/import/mapping. `vb2_dma_contig_plane_dma_addr()` converts a vb2 plane cookie returned by `vb2_plane_cookie()` into a `dma_addr_t`. `vb2_dma_contig_set_max_seg_size()` configures the device DMA segment size, while `vb2_dma_contig_clear_max_seg_size()` is an inline no-op in this header.

## Control Flow
A driver assigns `q->mem_ops = &vb2_dma_contig_memops` before queue initialization. During buffer allocation or import, vb2 calls the memory backend through `vb2_mem_ops`. When programming hardware, the driver retrieves the plane DMA address with `vb2_dma_contig_plane_dma_addr()` and passes it to the device. Segment-size setup is usually done during probe before queue use.

## Dependencies
The header includes `videobuf2-v4l2.h` and Linux DMA mapping definitions. It depends on the generic vb2 cookie mechanism and on the device DMA API to enforce allocation and segment constraints.

## Integration Points
It integrates vb2 queues with devices that require a single DMA address per plane. V4L2 capture/output drivers commonly pair this header with `struct vb2_queue`, V4L2 ioctl helpers, and hardware register programming paths.

## Risks
`vb2_dma_contig_plane_dma_addr()` dereferences the cookie as a `dma_addr_t *`, so using it with the wrong memory backend is unsafe. Hardware/IOMMU segment limits must be set correctly before allocation. Non-contiguous hardware requirements or scatter/gather engines should use a different backend.

## Test and Build Signals
Build coverage requires videobuf2 and DMA mapping support. Runtime signals include successful buffer allocation, stable DMA addresses per plane, correct streaming on devices with contiguous DMA requirements, and no DMA mapping or IOMMU faults under maximum-resolution buffer sizes.
