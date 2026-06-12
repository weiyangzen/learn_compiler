# Research: sources/linux/drivers/media/pci/ivtv/ivtv-udma.h

## Purpose
Declares the ivtv user-DMA API and inline cache synchronization helpers for the shared UDMA SG descriptor array.

## Important APIs/Data Structures
Prototypes cover page-span calculation, SG list and firmware SG array filling, setup/unmap/free/alloc/prepare/start operations. Inline helpers are `ivtv_udma_sync_for_device` and `ivtv_udma_sync_for_cpu`, both operating on `itv->udma.SG_handle`.

## Control Flow
The inline flow syncs the whole UDMA descriptor array before device use or CPU inspection. Full transfer sequencing is implemented in `ivtv-udma.c`.

## Dependencies
Requires `struct ivtv`, `struct ivtv_user_dma`, `struct ivtv_dma_page_info`, DMA APIs, and `DMA_TO_DEVICE`.

## Integration Points
Included by YUV playback, framebuffer, and IRQ code that prepares or starts user-DMA transfers.

## Risks
The sync helpers assume `SG_handle` is valid and mapped. Callers must allocate/map descriptors before syncing and must serialize with `itv->udma.lock` or DMA flags.

## Test/Build Signals
Build checks validate type visibility. Runtime signals are clean DMA debug output and correct descriptor updates when UDMA is started from YUV and framebuffer paths.
