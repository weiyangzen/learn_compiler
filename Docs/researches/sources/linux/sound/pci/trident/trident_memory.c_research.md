# Research: sources/linux/sound/pci/trident/trident_memory.c

## Purpose

This file implements the Trident 4DWave-NX TLB memory allocator used to map ALSA PCM buffers into the chip's limited virtual audio address space. It allocates aligned blocks in the device TLB, fills TLB entries for scatter-gather or contiguous DMA buffers, and resets freed entries to a silent page.

## Important APIs/data structures

- `__set_tlb_bus()` writes one Trident 4096-byte page entry as a little-endian bus address, and `__tlb_to_addr()` reads one back.
- Host `PAGE_SIZE` conditionals define `ALIGN_PAGE_SIZE`, `MAX_ALIGN_PAGES`, `get_aligned_page()`, `aligned_page_offset()`, `page_to_addr()`, `set_tlb_bus()`, and `set_silent_tlb()` for 4 KiB, 8 KiB, or larger page sizes.
- `firstpg(blk)` and `lastpg(blk)` store the aligned page span in the `struct snd_trident_memblk_arg` extra area attached to an ALSA utility memory block.
- `search_empty()` finds a free aligned virtual-page range in `snd_util_memhdr`.
- `snd_trident_alloc_sg_pages()` maps an ALSA scatter-gather PCM buffer into TLB entries.
- `snd_trident_alloc_cont_pages()` maps a contiguous PCM buffer into TLB entries.
- Public `snd_trident_alloc_pages()` selects SG or contiguous mapping based on the substream DMA buffer type, and `snd_trident_free_pages()` releases the block.

## Control flow

Allocation starts when `trident_main.c` calls `snd_trident_alloc_pages()` during PCM hw_params for a device with `trident->tlb.entries`. The wrapper validates arguments and dispatches to SG or contiguous allocation. Each allocator validates runtime DMA size, obtains the TLB memory header, locks `hdr->block_mutex`, calls `search_empty()` to create a virtual block, validates each physical DMA page for 1 GiB range and 4 KiB alignment, and fills TLB entries with either `snd_pcm_sgbuf_get_addr()` results or incrementing contiguous DMA addresses.

Freeing validates arguments, locks the memory header, walks the block's aligned page range, resets each TLB entry to the silent page through `set_silent_tlb()`, and frees the utility memory block.

## Dependencies

This file depends on `trident.h` for TLB constants and structures, ALSA utility memory block internals, ALSA PCM scatter-gather buffer helpers, Linux mutexes, PCI/DMA address types, endian conversion, and raw I/O support through included headers. The actual TLB table, silent page, and memory header are allocated by `snd_trident_tlb_alloc()` in `trident_main.c`.

## Integration points

- `snd_trident_allocate_pcm_mem()` in `trident_main.c` calls `snd_trident_alloc_pages()` for NX TLB-backed runtime buffers and stores the returned block in `voice->memblk`.
- PCM prepare paths use `voice->memblk->offset` as the hardware loop begin address when virtual memory is active.
- `snd_trident_hw_free()` calls `snd_trident_free_pages()` to clear TLB entries and release virtual space.
- The proc output in `trident_main.c` reports `trident->tlb.memhdr` memory size, used bytes, and available bytes.

## Risks

- The allocator assumes DMA pages are 4 KiB aligned and below 1 GiB; violating either condition aborts allocation after partially creating a block.
- Host page sizes larger than the Trident page size require filling multiple TLB entries per aligned page, and the comment notes that some tail blocks can become unusable if alignment does not divide the maximum size cleanly.
- `search_empty()` relies on the utility memory block list being sorted by offset and on `block_extra_size` having been set for `snd_trident_memblk_arg`.
- The SG allocator advances offsets by host `PAGE_SHIFT`, while TLB entries represent Trident pages; this is handled by the page-size macros but is easy to break.
- TLB entries are not explicitly flushed here after writes; correctness depends on the hardware observing memory updates as programmed by the existing driver model.

## Test/build signals

- Build success requires `trident.h` TLB fields and ALSA utility memory APIs to match the implementation.
- Runtime success on NX includes `snd_trident_tlb_alloc()` creating a table, SG playback buffers allocating TLB blocks, PCM prepare using virtual offsets, audio playback progressing, and free paths returning entries to the silent page.
- Tests should cover allocation/free for SG and contiguous buffers, buffer_changed reallocations, different host `PAGE_SIZE` builds if supported, maximum-size rejection, invalid DMA address handling, and repeated allocation fragmentation.
- Failure signals include `NULL` from `snd_trident_alloc_pages()`, "max memory size is 1GB!!" or "page is not aligned" logs, stale non-silent TLB entries after free, and proc memory accounting that does not return to free after hw_free.
