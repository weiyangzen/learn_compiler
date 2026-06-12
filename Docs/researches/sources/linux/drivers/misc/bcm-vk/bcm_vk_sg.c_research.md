# Research: sources/linux/drivers/misc/bcm-vk/bcm_vk_sg.c

## Purpose
Converts user-space transfer buffers into DMA-mapped scatter-gather lists consumable by the Broadcom VK device, and tears those mappings down after completion or cleanup.

## Important APIs/Data Structures
Public functions are `bcm_vk_sg_alloc` and `bcm_vk_sg_free`. Internal helpers are `bcm_vk_dma_alloc` and `bcm_vk_dma_free`. The file uses `struct bcm_vk_dma` to hold pinned pages, coherent SGL memory, DMA handle, length, and direction, plus packed `struct _vk_data` entries containing size/address pairs.

## Control Flow
Allocation takes each `_vk_data` plane. If both address and size are present, it pins the user pages with `get_user_pages_fast`, allocates a coherent SGL buffer, maps each page with `dma_map_page`, compresses physically contiguous DMA pages into one SGL entry up to a 16 MiB chunk limit, writes SGL metadata, and rewrites the `_vk_data` address/size to point to the device-visible SGL. If a plane has only address or only size, allocation fails. On partial failure, previously allocated planes are freed. Freeing walks the SGL entries, unmaps DMA pages, frees the coherent SGL, releases pinned pages, frees the page array, clears the SGL pointer, and reports how many mappings were processed.

## Dependencies
Depends on Linux DMA mapping, page pinning, page math, unaligned access helpers, UAPI `_vk_data` shape from `<uapi/linux/misc/bcm_vk.h>`, and local declarations in `bcm_vk_sg.h`.

## Integration Points
`bcm_vk_msg.c` calls this for `VK_FID_TRANS_BUF` messages before queueing them to firmware, then frees mappings when responses are read or pending requests are drained. The modified `_vk_data` fields become part of the outgoing VK message payload.

## Risks
Several early error paths inside `bcm_vk_dma_alloc` return after page pinning or page mapping without fully unwinding all prior resources; callers only clean planes whose `sglist` exists. DMA direction and `get_user_pages_fast` write intent must match upload/download semantics. The SGL length is worst-case one entry per page, so large transfers can allocate substantial coherent memory.

## Test/Build Signals
Build requires DMA mapping and GUP APIs. Runtime signals include debug logs for page counts and SGL sizes, invalid `_vk_data` error logs, successful transfer responses through `bcm_vk_msg.c`, and absence of DMA drain warnings on release.
