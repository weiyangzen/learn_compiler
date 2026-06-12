# Research: sources/linux/drivers/misc/genwqe/card_utils.c

## Purpose
Provides shared GenWQE utility code: endian MMIO accessors, card-specific CRC32, coherent DMA wrappers, user-page pinning and DMA mapping, SGL creation, reset/interrupt helpers, FFDC register collection, virtual-function register windows, clock decoding, and trap control.

## Important APIs/Data Structures
Important functions include `__genwqe_readq/writeq`, `__genwqe_readl/writel`, `genwqe_init_crc32()`, `genwqe_crc32()`, `genwqe_user_vmap()`, `genwqe_user_vunmap()`, `genwqe_alloc_sync_sgl()`, `genwqe_setup_sgl()`, `genwqe_free_sync_sgl()`, `genwqe_card_reset()`, `genwqe_set_interrupt_capability()`, `genwqe_read_ffdc_regs()`, and `genwqe_ffdc_buff_read()`.

## Control Flow
MMIO wrappers reject injected hardware failure, missing mappings, or offline PCI channels and convert big-endian register values. User mapping pins pages, allocates a combined page and DMA-address list, maps each page for DMA, and unwinds on partial failure. SGL allocation creates a coherent descriptor list plus bounce buffers for partial first/last pages; setup fills GenWQE chained descriptors and free copies bounce data back for write mappings. FFDC functions first size available register dumps, then walk extended error and diagnostic maps.

## Dependencies
Depends on PCI DMA APIs, pin-user-pages APIs, scatter-gather layouts from `card_ddcb.h`, GenWQE register constants, vmalloc/page helpers, and Linux endian primitives.

## Integration Points
Used by DDCB execution, char-device memory fixups, flash CRC generation, sysfs/debugfs display, service-layer setup, and health/error recovery paths.

## Risks
Pinned-page lifetime and dirty accounting must match DMA direction; the code maps pages bidirectionally even when comments note read/write distinctions. Partial-page bounce buffers require correct copy-in/copy-out or data corruption can occur. MMIO wrappers hide injected errors as all-ones reads. FFDC collection must respect caller-provided buffer sizes.

## Test/Build Signals
Build requires current DMA and `pin_user_pages_fast()` APIs. Runtime signals include successful mmap/pin/SGL DDCB transfers, expected CRC32 for flash chunks, working MSI allocation/free, FFDC debugfs reads, and reset behavior on privileged cards.
