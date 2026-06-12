# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_opr.c

## Purpose
`s5p_mfc_opr.c` is the common hardware-operation selector and private-buffer allocator for the Samsung MFC driver. It chooses v5 versus v6+ operation tables, initializes register mappings for v6+ hardware, and provides shared DMA/private memory allocation helpers used by the version-specific operation files.

## Important APIs/Data Structures
- `s5p_mfc_init_hw_ops()` selects `s5p_mfc_init_hw_ops_v6()` or `s5p_mfc_init_hw_ops_v5()` and sets the warning-code threshold.
- `s5p_mfc_init_regs()` initializes `dev->mfc_regs` for v6+ hardware.
- `s5p_mfc_alloc_priv_buf()` allocates an MFC private buffer either from a pre-reserved bitmap region or from coherent DMA memory.
- `s5p_mfc_release_priv_buf()` releases a private buffer back to the bitmap allocator or coherent DMA.
- `s5p_mfc_alloc_generic_buf()` and `s5p_mfc_release_generic_buf()` always allocate/release coherent DMA memory.
- `struct s5p_mfc_priv_buf` carries size, virtual address, DMA address, and memory context.

## Control Flow
Hardware selection is a simple version branch on `IS_MFCV6_PLUS(dev)`. Private-buffer allocation first checks whether `dev->mem_virt` exists, meaning a pre-allocated memory window is managed with `dev->mem_bitmap`; if so it finds a 64 KiB-aligned page range and derives virtual/DMA addresses from the device base. Otherwise it uses `dma_alloc_coherent()` on the selected memory device and validates the DMA address against the bank base. Release mirrors the allocation path.

## Dependencies
This file depends on the common MFC structures, debug logging, version macros, bitmap helpers, DMA coherent allocation, memory-bank definitions, and the v5/v6 operation headers.

## Integration Points
Version-specific operation files call the allocation helpers for instance, context, scratch, DPB, and codec-private buffers. The core probe path calls the initialization functions to install `dev->mfc_ops`, `dev->mfc_regs`, and warning ranges before command execution begins.

## Risks
Memory allocation correctness depends on bank context selection, page counts, and 64 KiB alignment. The reserved-memory path assumes `b->size` is page-aligned enough for bitmap counting. The coherent path rejects DMA addresses below the configured bank base, so platform memory configuration errors surface as allocation failure.

## Test/Build Signals
Build signals include successful linkage with both v5 and v6 operation providers. Runtime validation should cover reserved-memory and DMA-coherent allocation modes, both memory banks, allocation failure cleanup, and v5/v6 hardware initialization.
