# Research: sources/linux/arch/sparc/mm/init_64.c

## Purpose
This is the central SPARC64 MM initialization and support file. It configures page-table geometry, TLB and TSB behavior, kernel linear mappings, NUMA topology, OBP/hypervisor mapping inheritance, page protections, huge-page capabilities, context allocation, cache/TLB maintenance helpers, and several exported page-management routines.

## Important APIs/Data Structures
- Boot-time state: `kern_linear_pte_xor`, `cpu_pgsz_mask`, `prom_trans`, `kern_locked_tte_data`, `PAGE_OFFSET`, `VMALLOC_END`, `numa_latency`, `tlb_context_cache`, `mmu_context_bmap`.
- Major entry points/helpers: `paging_init`, `bootmem_init`, `setup_page_offset`, `kernel_physical_mapping_init`, `read_obp_memory`, `read_obp_translations`, `inherit_prom_mappings`, `update_mmu_cache_range`, `flush_dcache_folio`, `flush_icache_range`, `__flush_tlb_all`, `hugetlb_setup`, `vm_get_page_prot`, `kern_addr_valid`.
- NUMA structures: `node_mem_mask`, `mdesc_mlgroup`, `mdesc_mblock`.
- Huge-page and TSB helpers: `arch_hugetlb_valid_size`, `hugetlbpage_init`, `__update_mmu_tsb_insert`, `update_mmu_cache_pmd`.

## Control Flow
- Early boot reads firmware memory banks, sanitizes and sorts them, sets VA-hole layout based on CPU family, patches TSB-access instruction sequences, and initializes sun4u or sun4v page-protection/linear-mapping encodings.
- The file then remaps and locks the kernel image into TLBs, preserves OBP mappings, builds memblock/NUMA state, constructs kernel linear page tables for all physical RAM, and flushes TSB/TLB state so the new mappings become authoritative.
- Runtime helpers manage cache/TLB maintenance, MMU context rollover, TSB insertion after faults, huge-page secondary TSB setup, and sparsemem/vmemmap population.
- Late init registers memory resources, zero-page state, protection maps, and copy/highpage helpers, including ADI tag propagation on capable systems.

## Dependencies
- Pulls in a large cross-section of kernel MM, memblock, NUMA, IO, seq_file, bootmem_info, and SPARC MMU/TLB/hypervisor/firmware headers.
- Depends on many external architecture helpers from TSB, hypervisor, trap, cache, and machine-description subsystems.

## Integration Points
- Acts as the anchor file for SPARC64 memory management and early boot.
- Integrates with HugeTLB, THP-adjacent PMD updates, memblock/NUMA setup, OBP and sun4v hypervisor interfaces, module/VM layout constants, and exported page copy/protection APIs used by generic MM.
- Its state is referenced by assembly TLB-miss paths through declarations in `init_64.h`.

## Risks
- The file mixes very early boot mechanics, runtime MM helpers, hypervisor/firmware interop, and CPU-family-specific page-size policy, so local changes can have cross-phase effects.
- Self-patching instruction sequences, TSB physical-address patching, and context-wrap logic are hard to validate by inspection alone.
- NUMA parsing from machine descriptions and address-mask rules can fail in machine-specific ways that are hard to reproduce.

## Test/Build Signals
- Always built as `init_64.o` for SPARC64 and exports several symbols consumed elsewhere.
- High-value signals include successful early boot across sun4u and sun4v, valid kernel linear mappings, correct huge-page enablement, stable context rollover, and correct `/proc`-style MMU info output.
