# Research: sources/linux/arch/x86/mm/kaslr.c

## Purpose
Implements x86-64 virtual-memory layout randomization for major kernel regions: direct map, vmalloc, and vmemmap. It computes randomized bases while preserving ordering and ensuring room for each region’s size and padding requirements.

## Important APIs/data structures
- `struct kaslr_memory_region { unsigned long *base; unsigned long *end; unsigned long size_tb; }`.
- `kernel_randomize_memory()`: main region layout randomizer.
- `init_trampoline_kaslr()`: creates a low-memory trampoline mapping compatible with randomized direct-map placement.
- Global `direct_map_physmem_end`.
- Helper `get_padding()`.

## Control flow
`kernel_randomize_memory()` computes the virtual address window between `__PAGE_OFFSET_BASE_{L4,L5}` and `CPU_ENTRY_AREA_BASE`, initializes region sizes in terabytes, shrinks direct-map size when possible to gain entropy, derives vmemmap size from direct-map coverage, subtracts required padding from the total entropy pool, then iterates each region in fixed order. For each one it draws random bytes, aligns the chosen entropy to PUD granularity, sets the region base, advances by the region size, records the direct-map end if applicable, then inserts at least one PUD-sized gap before the next region.

`init_trampoline_kaslr()` allocates low pages and copies the existing low-1MB direct-map PUD into a separate trampoline page-table path so AP startup and real-mode trampoline code still have identity/low mappings even when the main direct map moved.

## Dependencies
- KASLR entropy source helpers such as `kaslr_get_random_long()` and `prandom_*`.
- Global layout constants from x86 setup/MM init (`page_offset_base`, `vmalloc_base`, `vmemmap_base`, `max_pfn`).
- `alloc_low_page()` from shared x86 MM init.

## Integration points
- Called from x86 MM initialization before full direct-map/vmalloc/vmemmap setup.
- Shapes the addresses later consumed by page-table population code and module/vmalloc allocation policy.
- The trampoline helper is used by shared `init.c` via `init_trampoline()`.

## Risks
- The algorithm assumes the region ordering stays fixed; adding new high-level regions requires updating the entropy accounting.
- Direct-map shrinking conflicts with `CONFIG_ZONE_DEVICE`, and the file explicitly preserves larger mapping in that configuration.
- Trampoline handling differs between 4-level and 5-level paging; incorrect low-page table copying would break AP bring-up or low-memory transitions.

## Test/build signals
- Active only when KASLR memory randomization is enabled on x86-64.
- Runtime evidence comes from randomized `page_offset_base`, `vmalloc_base`, and `vmemmap_base`, and successful CPU trampoline use during boot.
