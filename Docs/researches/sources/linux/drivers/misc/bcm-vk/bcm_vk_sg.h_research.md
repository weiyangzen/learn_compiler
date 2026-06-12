# Research: sources/linux/drivers/misc/bcm-vk/bcm_vk_sg.h

## Purpose
Declares the Broadcom VK scatter-gather DMA data structures and allocation/free API used to convert user buffers into firmware-readable DMA SGL descriptors.

## Important APIs/Data Structures
`struct bcm_vk_dma` stores pinned user pages, page count, coherent SGL pointer, DMA handle, SGL length in bytes, and DMA direction. The SGL format is documented as a little-endian `u32` array: number of segments, total transfer size, then repeated size/address-low/address-high triplets. `struct _vk_data` is a packed size/address pair used in VK transfer messages. Public APIs are `bcm_vk_sg_alloc` and `bcm_vk_sg_free`.

## Control Flow
The header has no runtime flow. It establishes the data contract consumed by `bcm_vk_sg.c` and by message-building code that locates `_vk_data` plane descriptors in a transfer-buffer message.

## Dependencies
Includes `<linux/dma-mapping.h>` and relies on kernel `struct page`, `dma_addr_t`, and DMA direction constants. It is included by `bcm_vk_msg.h` and `bcm_vk_sg.c`.

## Integration Points
The `_vk_data` layout is part of the message payload shared with user space and firmware. `bcm_vk_wkent` embeds an array of `struct bcm_vk_dma` so each pending message can own up to `VK_DMA_MAX_ADDRS` active mappings until the response or cleanup path frees them.

## Risks
The packed `_vk_data` layout and documented SGL word order are ABI-sensitive. Callers must pass a `dma` array with at least `num` entries and call `bcm_vk_sg_free` exactly once for successfully allocated mappings to avoid pinned-page and coherent-DMA leaks.

## Test/Build Signals
Compile validation occurs through `bcm_vk_sg.c` and `bcm_vk_msg.c`. Runtime evidence is successful DMA transfer message handling and correct cleanup counts returned through `bcm_vk_sg_free`.
