# Research: sources/linux/drivers/media/pci/ivtv/ivtv-udma.c

## Purpose
Implements user-space DMA setup for transfers into decoder/OSD memory, including page pinning, scatter-gather construction, highmem bounce handling, DMA mapping, starting hardware UDMA, and cleanup.

## Important APIs/Data Structures
Exports `ivtv_udma_get_page_info`, `ivtv_udma_fill_sg_list`, `ivtv_udma_fill_sg_array`, `ivtv_udma_alloc`, `ivtv_udma_setup`, `ivtv_udma_unmap`, `ivtv_udma_free`, `ivtv_udma_start`, and `ivtv_udma_prepare`. Key structures are `struct ivtv_user_dma`, `struct ivtv_dma_page_info`, scatterlists, `SGarray`, pinned page arrays, and UDMA flags.

## Control Flow
Setup computes page span for the user buffer, pins pages, fills a scatterlist with optional bounce pages for highmem, maps the SG list, builds firmware SG descriptors, marks the last descriptor with an interrupt bit, and syncs descriptors for the device. Prepare starts UDMA immediately if no DMA is active, otherwise marks it pending. Unmap reverses SG mapping and unpins pages.

## Dependencies
Depends on pin-user-pages APIs, scatterlist and DMA mapping APIs, page/highmem helpers, ivtv register access, wait flag conventions, and `itv->dma_reg_lock`.

## Integration Points
Used by YUV frame upload and ivtvfb writes/ioctls. IRQ completion clears UDMA flags and wakes `dma_waitq`.

## Risks
Pinned pages, bounce pages, and SG maps must be balanced on all errors. Descriptor length and destination offsets must match firmware expectations. Pending UDMA shares global DMA state with stream DMA.

## Test/Build Signals
Runtime checks should include aligned and unaligned user buffers, highmem-capable systems, interrupted DMA waits, DMA API debug, and repeated setup/unmap cycles without leaked pins.
