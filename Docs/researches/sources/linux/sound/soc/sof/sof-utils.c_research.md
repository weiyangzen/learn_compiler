# Research: sources/linux/sound/soc/sof/sof-utils.c

## Purpose
This file provides a generic SOF utility for building the compressed DMA page table format expected by SOF firmware.

## Important APIs/Data Structures
The exported API is `snd_sof_create_page_table(struct device *dev, struct snd_dma_buffer *dmab, unsigned char *page_table, size_t size)`. It consumes an ALSA SG DMA buffer and writes packed page frame numbers into a firmware page table.

## Control Flow
The function computes the number of aligned SG pages with `snd_sgbuf_aligned_pages`. For each page, it obtains the physical address through `snd_sgbuf_get_addr`, shifts to PFN, computes a 2.5-byte packed offset, and writes little-endian PFN fields. Even and odd entries are packed differently so two 20-bit PFNs occupy five bytes.

## Dependencies
It depends on ALSA memory allocation helpers, unaligned little-endian accessors, and SG DMA buffers.

## Integration Points
SOF PCM/compressed stream setup uses this helper to communicate host buffer pages to firmware.

## Risks
Callers must allocate a page table buffer large enough for the compressed representation. The helper assumes the SOF firmware 20-bit PFN packing format and page-aligned SG buffer layout.

## Test/Build Signals
Build requires ALSA memalloc helpers. Runtime validation should compare generated table bytes against known PFN inputs and verify playback/capture DMA works across buffers spanning odd and even page counts.
