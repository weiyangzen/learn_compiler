# Research: sources/linux/drivers/vfio/pci/pds/dirty.c

## Purpose
This file implements VFIO DMA dirty-page logging for PDS devices using the firmware seq/ack bitmap protocol.

## Important APIs/Data Structures
- VFIO log ops are `pds_vfio_dma_logging_start()`, `pds_vfio_dma_logging_stop()`, and `pds_vfio_dma_logging_report()`.
- `pds_vfio_dirty` tracks active regions and enabled state.
- `pds_vfio_region` stores guest IOVA range metadata, host sequence and acknowledgement bitmaps, per-region firmware bitmap offsets, and a DMA-mapped SGL used for bitmap transfer.

## Control Flow
Start locks `state_mutex`, marks host VF migration in progress, queries dirty tracking status, coalesces VFIO IOVA ranges if firmware supports fewer regions than requested, sends enable with a DMA region-info array, allocates local region state, and marks logging enabled. Report locates the region containing the requested IOVA, computes a 64-bit-aligned bitmap window, reads the firmware sequence bitmap, XORs it with the acknowledgement bitmap, sets changed pages in `iova_bitmap`, copies sequence to ack, and writes the ack bitmap back. Stop disables tracking, frees SGLs/bitmaps/regions, and clears host VF migration status.

## Dependencies
The file depends on interval-tree IOVA ranges, `vfio_combine_iova_ranges()`, `struct iova_bitmap`, PDS admin queue dirty commands from `cmds.c`, DMA mapping, `vmalloc_to_page()`, scatterlist helpers, and PDS dirty-region structures.

## Integration Points
`vfio_dev.c` publishes these functions through `struct vfio_log_ops`. `pci_drv.c` invokes dirty cleanup during recovery through `pds_vfio_reset()`. `cmds.c` performs the firmware command submissions.

## Risks
Bitmap math is alignment-sensitive: region page counts, byte offsets, and 64-bit chunks must match firmware expectations. The code assumes a requested report lies within one tracked region. If start partially succeeds, cleanup must disable firmware tracking and free all local resources. Dirty state is serialized by `state_mutex`.

## Test/Build Signals
Useful signals are dirty logging start with supported seq/ack status, correct adjusted page size/regions, report calls setting expected `iova_bitmap` bits, clean stop, and no DMA mapping leaks or invalid bitmap-offset errors.
