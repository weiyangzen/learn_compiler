# Research: sources/linux/arch/x86/mm/init.c

## Purpose
Hosts shared x86 MM initialization logic used by both 32-bit and 64-bit builds: cache-mode translation tables, low-page allocation for page tables, direct-map construction strategy, early CR4/page-size feature setup, freeing of init memory, `/dev/mem` policy, swapfile size constraints, and execmem layout setup.

## Important APIs/data structures
- Cache mode tables: `__cachemode2pte_tbl`, `__pte2cachemode_tbl`, with public helpers `cachemode2protval()`, `pgprot2cachemode()`, `x86_has_pat_wp()`, `update_cache_mode_entry()`.
- Low-page allocator state: `pgt_buf_start/end/top`, `alloc_low_pages()`, `early_alloc_pgt_buf()`, `after_bootmem`.
- Direct-map planning: `struct map_range`, `split_mem_range()`, `init_memory_mapping()`, `init_range_memory_mapping()`, `memory_map_top_down()`, `memory_map_bottom_up()`, `init_mem_mapping()`.
- Mapping coverage tracking: `pfn_mapped[]`, `nr_pfn_mapped`, `pfn_range_is_mapped()`.
- Cleanup and policy helpers: `free_init_pages()`, `free_kernel_image_pages()`, `free_initmem()`, `free_initrd_mem()`, `devmem_is_allowed()`, `arch_zone_limits_init()`, `arch_max_swapfile_size()`, `execmem_arch_setup()`.

## Control flow
Early boot initializes a small BRK-backed page-table buffer via `early_alloc_pgt_buf()`. `probe_page_size_mask()` then enables PSE/PGE/GBPAGE-related policy, updates CR4, and sets the supported/default kernel PTE masks, including PTI-induced non-global restrictions.

`init_mem_mapping()` drives construction of the direct map. It maps the ISA hole first, prepares the real-mode trampoline, then chooses top-down or bottom-up mapping based on memblock allocation policy. Under the hood `init_range_memory_mapping()` iterates RAM ranges from memblock, `split_mem_range()` breaks them into 4K/2M/1G-compatible segments, and `kernel_physical_mapping_init()` from arch-specific files installs the actual page tables. The function finishes by loading `swapper_pg_dir`, flushing TLBs, delegating to hypervisor hooks, and running `early_memtest()`.

Later boot frees init sections through `free_initmem()` and `free_initrd_mem()`, after re-encrypting any temporarily decrypted memory and optionally unmapping freed pages under debug-pagealloc or PTI. `execmem_arch_setup()` computes module/JIT allocation windows, optionally KASLR-randomized.

## Dependencies
- memblock/e820 for RAM discovery and allocation.
- x86 arch hooks: `kernel_physical_mapping_init()` / `kernel_physical_mapping_change()` from `init_32.c` or `init_64.c`, hypervisor callbacks, PTI, KASLR, PAT/memtype code, text patching, execmem.
- TLB/page-table infrastructure: CR3 reloads, `__flush_tlb_all()`, per-CPU `tlb_state`.
- Security/perf features: PTI, L1TF mitigation, PCID capability checks, page attribute handling.

## Integration points
- Central shared layer included by architecture-specific init files through `mm_internal.h`.
- Feeds many later subsystems: ioremap/PAT cache-mode decisions, memremap encryption adjustments, `/dev/mem`, swap sizing, execmem/module layout, zone setup.
- Exposes `pfn_mapped[]` used by KASAN initialization to populate shadow only for mapped RAM.

## Risks
- Direct-map construction is highly order-dependent: page-table allocation source, memblock direction, large-page splitting, and TLB flush points must stay consistent.
- Cache-mode translation tables are globally shared; incorrect updates can corrupt PAT behavior far outside boot.
- `devmem_is_allowed()` and swap-size policy encode security-sensitive architecture behavior.
- The code carries CPU-specific workarounds such as PCID disablement on buggy microcode, so stale assumptions about hardware can break correctness rather than just performance.

## Test/build signals
- Heavily config-sensitive: `CONFIG_X86_32/64`, `CONFIG_RANDOMIZE_MEMORY`, `CONFIG_PTI`, `CONFIG_SWAP`, `CONFIG_EXECMEM`, `CONFIG_ADDRESS_MASKING`, `CONFIG_BLK_DEV_INITRD`.
- Runtime signals include boot logs for direct-map page sizes, memory-map debug output, PCID disable notices, read-only/NX initmem transitions, and execmem range behavior.
- Strong regression coverage comes from booting across different RAM topologies, PTI/L1TF combinations, and hotplug/memremap consumers that depend on `pfn_mapped`.
