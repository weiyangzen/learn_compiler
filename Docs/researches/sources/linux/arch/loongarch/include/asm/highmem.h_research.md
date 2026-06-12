# Research: sources/linux/arch/loongarch/include/asm/highmem.h

## Purpose
Defines the LoongArch-side contract for highmem mapping helpers. The file comment highlights highmem.h: virtual kernel memory mappings for high memory used in config_highmem systems for memory pages which are not addressable by direct kernel virtual addresses. copyright (c) 2025 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: ARCH_HAS_KMAP_FLUSH_TLB, LAST_PKMAP, LAST_PKMAP_MASK, PKMAP_NR, PKMAP_ADDR, flush_cache_kmaps, arch_kmap_local_post_map, arch_kmap_local_post_unmap
- functions/hooks: kmap_flush_tlb

## Control Flow
There is little executable flow in this header. Its main effect is to shape how other LoongArch code compiles, what constants it uses, and which externally implemented helpers it is allowed to call.

## Dependencies
- includes: <asm/kmap_size.h>
- configuration toggles referenced directly: CONFIG_HIGHMEM
- externally provided symbols: pkmap_page_table

## Integration Points
Integrated by the memory-management stack. Page-table setup, TLB management, direct-map access, sanitizers, and huge-page code all depend on these definitions being internally consistent.

## Risks
Address-translation mistakes are high impact here. Wrong PFN math, ASID handling, or fixmap boundaries can destabilize boot, corrupt memory, or create hard-to-reproduce TLB bugs.

## Test/Build Signals
Signals come from clean MM builds and from runtime paths that allocate page tables, switch address spaces, map pages, and trigger sanitizer or huge-page code without address faults.
