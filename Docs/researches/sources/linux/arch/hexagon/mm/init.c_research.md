# Research: sources/linux/arch/hexagon/mm/init.c

## Purpose
This file performs Hexagon architecture memory-management initialization after early boot. It establishes zone limits, builds paging structures, reserves DMA-coherent space, parses early memory parameters, and finalizes the architecture memory map.

## Important APIs/Data Structures
Key routines are `sync_icache_dcache()`, `arch_zone_limits_init()`, `paging_init()`, `early_mem(char *p)`, and `setup_arch_memory()`. Important local policy macros include `DMA_RESERVE`, `DMA_CHUNKSIZE`, and `DMA_RESERVED_BYTES`, which define the low-memory carveout later used by DMA initialization.

## Control Flow
Initialization starts with memory-size or boot parameter parsing in `early_mem()`, computes zone boundaries, constructs the page tables and allocator-visible memory structures in `paging_init()`, reserves the DMA coherent region, and exposes the final layout through `setup_arch_memory()`. `sync_icache_dcache()` supplies a low-level coherency hook for page mappings.

## Dependencies
The file depends on generic MM, memblock, highmem, atomic, section, TLB, setup, and MMU headers. It also assumes the early page-directory template from `vm_init_segtable.S` and linker symbols such as `_end` are already available.

## Integration Points
`kernel/setup.c` calls into this code during architecture boot, `kernel/dma.c` explicitly relies on its low-memory reservation policy, and TLB/cache code uses the paging and coherency model it establishes. Generic allocator and zone setup also consume its exported boundaries.

## Risks
Memory initialization bugs can create overlapping reservations, missing RAM, or bad page tables that only fail much later. The fixed DMA reservation policy is another risk point because it trades usable low memory for coherent space and must match the DMA backend’s assumptions exactly.

## Test/Build Signals
Compile coverage is unconditional through the Hexagon MM Makefile. Runtime signals include correct memory totals at boot, successful paging activation, valid zone setup, and correct coherent DMA allocation behavior.
