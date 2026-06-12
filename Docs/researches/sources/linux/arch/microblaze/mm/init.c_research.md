# Research: sources/linux/arch/microblaze/mm/init.c

## Purpose
Initializes MicroBlaze memory-management state, physical memory limits, lowmem/highmem layout, and early MMU mappings.

## Important APIs/Data Structures
Owns global memory markers such as `mem_init_done`, `klimit`, `memory_start`, `memory_size`, and `lowmem_size`. Key entry points are `arch_zone_limits_init()`, `setup_memory()`, `mem_init()`, `page_is_ram()`, and `mmu_init()`.

## Control Flow
`setup_memory()` derives `min_low_pfn`, `max_low_pfn`, and `max_pfn` from `memory_start`, `lowmem_size`, and `memory_size`, then calls `paging_init()` to clear fixmaps and optionally set up highmem. `mmu_init()` is the heavy early-boot path called from assembly: it validates total RAM against minimum/kernel size constraints, derives lowmem/highmem sizing, applies a `mem=` command-line cap, reserves the kernel image and initrd in memblock, programs MMU hardware policy, maps all RAM with `mapin_ram()`, sets the `ioremap` space bounds, initializes MMU contexts, raises the memblock current allocation limit, scans reserved memory, reserves CMA space, and dumps memblock state. The file also defines the MicroBlaze `protection_map`.

## Dependencies
Depends on memblock, early OF reserved-memory scan, DMA contiguous reservation, page-table helpers from `pgtable.c`, and MMU context init.

## Integration Points
Boot assembly in `head.S` and setup code in `setup.c` feed into this file. Its globals are consumed by mapping and I/O-remap code.

## Risks
This file establishes core physical-memory limits and the linear mapping. Any error in reservation, lowmem truncation, or memblock limits would corrupt later allocations or mappings.

## Test/Build Signals
Runtime signals are the printed PFN ranges, memblock dump, and reboot-on-invalid-memory checks.
