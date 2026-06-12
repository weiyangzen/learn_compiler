# Research: sources/linux/include/sound/memalloc.h

## Purpose
This header declares ALSA DMA and audio-buffer allocation abstractions. It normalizes continuous, device, write-combined, IRAM, vmalloc, scatter-gather, noncontiguous, and noncoherent buffer types for PCM and related drivers.

## Important APIs/Data Structures
`struct snd_dma_device` records allocation type, DMA direction, explicit-sync need, and device. `struct snd_dma_buffer` records the device descriptor, virtual area, DMA address, byte size, and allocator private data. APIs include `snd_dma_alloc_dir_pages`, `snd_dma_alloc_pages`, `snd_dma_alloc_pages_fallback`, `snd_dma_free_pages`, `snd_dma_buffer_mmap`, `snd_dma_buffer_sync`, `snd_sgbuf_get_addr`, `snd_sgbuf_get_page`, `snd_sgbuf_get_chunk_size`, `snd_devm_alloc_dir_pages`, and `snd_devm_alloc_pages`.

## Control Flow
Drivers request a buffer of a given type and direction, use the returned virtual/DMA addresses for hardware or mmap, synchronize noncoherent buffers when needed, and free the buffer during teardown. Device-managed allocation ties cleanup to the device lifecycle.

## Dependencies
The header includes Linux DMA direction and page-size definitions and forward-declares device, VMA, and SG table types. Buffer-type aliases depend on `CONFIG_GENERIC_ALLOCATOR`, `CONFIG_SND_DMA_SGBUF`, and `CONFIG_HAS_DMA`.

## Integration Points
ALSA PCM runtime buffers, HDA stream pages, embedded DSP buffers, and mmap paths use these abstractions to allocate memory compatible with each device's DMA constraints.

## Risks
Wrong buffer type or direction can cause DMA mapping failures or cache incoherency. SG helper use assumes `private_data` has the expected allocator-owned shape. Callers must not touch allocator-private data except through provided helpers.

## Test/Build Signals
Build signals are DMA, SG-buffer, and non-DMA configuration combinations. Runtime signals include successful PCM buffer allocation, mmap operation, address/page lookup, cache synchronization on noncoherent systems, and no leaks after stream teardown.
