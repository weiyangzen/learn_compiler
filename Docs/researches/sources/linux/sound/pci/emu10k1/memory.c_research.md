# Research: sources/linux/sound/pci/emu10k1/memory.c

## Purpose
`memory.c` manages EMU10K1 sample/DMA memory and the chip page table block (PTB). It maps ALSA PCM DMA buffers and synth sample allocations into the EMU hardware address space, maintains a software allocation header, and fills unmapped hardware pages with a silent page.

## Important APIs and Data Structures
- Public mapping/allocation APIs: `snd_emu10k1_memblk_map()`, `snd_emu10k1_alloc_pages()`, `snd_emu10k1_free_pages()`, `snd_emu10k1_alloc_pages_maybe_wider()`, `snd_emu10k1_synth_alloc()`, and `snd_emu10k1_synth_free()`.
- Public synth memory operations: `snd_emu10k1_synth_memset()`, `snd_emu10k1_synth_copy_from_user()`, and related copy helpers later in the file.
- `struct snd_emu10k1_memblk` extends ALSA utility memory blocks with mapped-page state, ordered mapped links, page range metadata, and a `map_locked` flag.
- `emu->memhdr` owns logical allocation ranges; `emu->mapped_link_head` and `emu->mapped_order_link_head` track current PTB mappings and eviction order.
- `emu->page_addr_table`, `emu->page_ptr_table`, `emu->ptb_pages`, and `emu->silent_page` are the hardware page address, CPU pointer, PTB memory, and silence fallback resources.

## Control Flow
Logical allocation first finds or creates an ALSA utility memory block. `emu10k1_memblk_init()` derives first/last hardware pages from the logical offset. For PCM DMA, `snd_emu10k1_alloc_pages()` finds an aligned logical range, fills page address entries from the substream scatter-gather buffer, marks the block `map_locked`, and maps it into the PTB.

PTB mapping searches for a free mapped-page hole with `search_empty_map_area()`. `map_memblk()` inserts the block in address order and LRU order, records the mapped page, and writes PTB entries for each page. If no PTB space is available, `snd_emu10k1_memblk_map()` evicts oldest unlocked mapped blocks until a sufficiently large hole appears.

Synth allocation differs from PCM allocation: it allocates driver-owned DMA pages for only the newly needed physical pages, supports adjacent logical blocks sharing boundary pages, then maps the block. Freeing unmaps PTB entries back to the silent page, releases allocated DMA pages, and frees the utility memory block.

The optional IOMMU workaround widens allocations by one page when an observed device overrun could otherwise cross an IOMMU mapping boundary. Synth free mirrors this widened size when freeing pages.

## Dependencies
This file depends on ALSA utility memory allocation, ALSA DMA allocation, PCM scatter-gather helpers, Linux list/mutex/spinlock primitives, PCI DMA addressing, and EMU constants such as `EMUPAGESIZE`, `MAXPAGES0`, `MAXPAGES1`, and `address_mode`.

## Integration Points
PCM playback in `emupcm.c` calls `snd_emu10k1_alloc_pages()` to expose ALSA DMA buffers to hardware voices. Synth and sample-loading code call the synth allocation/copy APIs. Voice setup uses the mapped page offset returned through `struct snd_emu10k1_memblk`. Driver initialization is responsible for allocating `ptb_pages`, `silent_page`, and page tables before these APIs run.

## Risks
The file has two distinct address spaces: logical ALSA utility-memory offsets and mapped PTB page indices. Confusing them can corrupt playback addressing. PTB eviction skips `map_locked` blocks; long-lived locked PCM buffers can fragment the small hardware mapping space. Page validity depends on `dma_mask` and `EMUPAGESIZE` alignment. The IOMMU workaround must stay synchronized between allocation and free paths. Several operations require `memhdr->block_mutex` or `emu->memblk_lock`; lock inversions would affect stream setup and synth loading.

## Test and Build Signals
Build coverage comes with EMU10K1 PCM and synth support. Runtime signals include successful PCM `hw_params` mappings, synth sample allocation/free cycles, and absence of rate-limited errors about invalid DMA addresses or unaligned pages. Stress tests should repeatedly open/close PCM streams and allocate/free synth blocks to exercise PTB eviction, locked mappings, and silent-page restoration.
