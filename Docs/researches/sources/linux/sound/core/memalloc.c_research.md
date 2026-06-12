# Research: sources/linux/sound/core/memalloc.c

## Purpose
This file implements generic ALSA DMA buffer allocation helpers. It selects allocation, free, mmap, address, page, chunk-size, and sync operations based on `snd_dma_buffer` type.

## Important APIs/Data Structures
`struct snd_malloc_ops` is the per-buffer-type operation table. Public APIs include `snd_dma_alloc_dir_pages()`, `snd_dma_alloc_pages_fallback()`, `snd_dma_free_pages()`, `snd_devm_alloc_dir_pages()`, `snd_dma_buffer_mmap()`, `snd_dma_buffer_sync()`, `snd_sgbuf_get_addr()`, `snd_sgbuf_get_page()`, and `snd_sgbuf_get_chunk_size()`. Implemented types include continuous, vmalloc, coherent device, write-combined, noncontiguous, noncoherent, optional SG fallback, and optional IRAM.

## Control Flow
Allocation records the requested type/device/direction, page-aligns size, dispatches through `snd_dma_get_ops()`, and fills `area`, `addr`, `bytes`, and private data. Fallback allocation halves size on `-ENOMEM`. Free/mmap/sync/address/page queries dispatch through the same ops table. Noncontiguous and SG paths allocate tables, map/vmap pages, and provide chunk continuity helpers.

## Dependencies
It depends on Linux DMA mapping APIs, vmalloc, genalloc/OF IRAM pools, scatter-gather helpers, optional x86 page attribute changes, and ALSA `sound/memalloc.h` types.

## Integration Points
PCM and hardware drivers use these helpers to allocate ring buffers and map them to userspace. The sync helpers integrate with noncoherent and noncontiguous DMA paths.

## Risks
The ops table is indexed by enum values, so invalid or unknown types produce warnings and NULL ops. Write-combined x86 paths must restore write-back attributes on free. SG fallback mixes manually allocated pages, DMA mapping, and vmap lifetime; every error label must unwind correctly. Direction-sensitive sync must avoid unnecessary or wrong cache maintenance.

## Test/Build Signals
Build varies by `CONFIG_HAS_DMA`, `CONFIG_SND_DMA_SGBUF`, `CONFIG_GENERIC_ALLOCATOR`, and architecture. Runtime validation includes successful PCM buffer allocation/mmap for each supported type, DMA sync correctness on noncoherent platforms, and clean fallback under memory pressure.
