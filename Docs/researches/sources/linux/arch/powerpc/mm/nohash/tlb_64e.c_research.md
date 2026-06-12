# Research: sources/linux/arch/powerpc/mm/nohash/tlb_64e.c

## Purpose
- Implements 64-bit Book3E-specific early MMU setup, especially hardware-tablewalk capability detection, page-size discovery, and bolted linear-map initialization.
- Handles PTE-page TLB invalidation details that differ between software-loaded and hardware-tablewalk Book3E variants.

## Important APIs/Data Structures
- `tlb_flush_pgtable()` invalidates TLB entries covering freed page-table pages, with separate logic for hardware tablewalk indirect entries versus software-loaded virtual page-table addresses.
- `setup_page_sizes()`, `early_init_mmu_global()`, `early_init_this_mmu()`, `early_init_mmu()`, and `early_init_mmu_secondary()` drive boot-time MMU configuration.
- Global state includes `mmu_vmemmap_psize`, `book3e_htw_mode`, `linear_map_top`, and `extlb_level_exc`.

## Control Flow
- Boot reads MMU configuration SPRs, classifies the core as BookE v1 or v2, marks supported page sizes in `mmu_psize_defs[]`, and enables indirect mappings only where the hardware advertises them.
- When hardware tablewalk is available on e6500-class parts, `early_init_mmu_global()` patches the data and instruction TLB miss vectors to branch into the e6500 handlers from `tlb_low_64e.S`.
- Per-core initialization programs MAS4 defaults, optionally bolts a quarter of TLB CAM entries for the linear map, and enforces a permanent memory cap because 64-bit nohash does not support highmem.

## Dependencies
- Depends on low-level Book3E assembly miss handlers and exception labels defined in `tlb_low_64e.S`.
- Uses SPR accessors, text patching, memblock limits, TLBCAM helpers such as `map_mem_in_cams()`, and page-size definitions shared with `tlb.c`.

## Integration Points
- Supplies globals consumed by ptdump and nohash page-table code, especially `mmu_vmemmap_psize` and `linear_map_top`.
- Its `tlb_flush_pgtable()` hook is part of page-table teardown paths that free PTE pages under `mmu_gather`.

## Risks
- The comments acknowledge incomplete hardware capability modeling: the page-size setup logic focuses on TLB0/TLB1 features and may not capture all indirect/direct combinations.
- Memory is permanently limited to the bolted linear map; unusual RAM layouts can silently leave physical memory unusable rather than faulting safely later.
- Runtime exception patching must stay aligned with the assembly labels and vector addresses; a mismatch would redirect misses into invalid code.

## Test/Build Signals
- Boot prints supported page sizes and whether Book3E hardware tablewalk is enabled, which is the primary runtime signal for this file.
- Behavior is gated by Book3E-64 configuration, MMU SPR contents, and SMP thread topology.
- No dedicated tests appear here; practical signals are successful early boot, correct vector patching, and stable large-memory mapping on e6500-class systems.
