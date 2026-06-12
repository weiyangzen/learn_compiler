# Research: sources/linux/arch/x86/include/asm/pgtable_64_types.h

## Purpose
Defines the x86-64 page-table types, dynamic 4-level/5-level geometry, and the canonical high-half virtual-address layout including vmalloc, vmemmap, modules, guard holes, and KMSAN subdivisions.

## Important APIs/Data Structures
- `pgtable_l5_enabled()`, `pgdir_shift`, and `ptrs_per_p4d` make the top-level geometry runtime-selectable between 4-level and 5-level paging.
- The type aliases and small structs for `pte_t`/`pmd_t` define the native 64-bit entry representation that the common pgtable helpers manipulate.
- Layout constants such as `GUARD_HOLE_BASE_ADDR`, `LDT_BASE_ADDR`, `VMALLOC_START`, `VMEMMAP_START`, `MODULES_VADDR`, `CPU_ENTRY_AREA_BASE`, and `EFI_VA_*` partition the x86-64 kernel address space.
- The KMSAN-only quartering of the vmalloc area (`VMALLOC_QUARTER_SIZE`, shadow/origin offsets, module metadata ranges) documents how sanitization reshapes the virtual map.

## Control Flow
This file is largely declarative, but runtime LA57 enablement changes `PGDIR_SHIFT`, `PTRS_PER_P4D`, `VMALLOC_SIZE_TB`, and the page-table sync mask. KMSAN configuration further changes how the vmalloc space is subdivided.

## Dependencies
- Includes: `<asm/sparsemem.h>`, `<linux/types.h>`, `<asm/kaslr.h>`.
- Configuration gates visible in this header: `CONFIG_RANDOMIZE_MEMORY`, `CONFIG_KMSAN`, `CONFIG_DEBUG_KMAP_LOCAL_FORCE_MAP`.
- Externally supplied state or entry points referenced directly: `extern unsigned int __pgtable_l5_enabled`, `extern unsigned int pgdir_shift`, `extern unsigned int ptrs_per_p4d`.
- Named types declared locally include `pteval_t`, `pmdval_t`, `pudval_t`, `p4dval_t`, `pgdval_t`, `pgprotval_t`, `pte_t`, `pmd_t`.

## Integration Points
- Used by `page_64_types.h`, `pgtable_64.h`, and common x86 MM code that needs the true runtime page-table depth and address-space partitioning.
- Directly relevant to KASLR, PTI, KMSAN, modules, EFI mappings, and CPU entry area placement.

## Risks
- The comments explicitly warn about KASLR overlap; this file encodes address-space contracts that many subsystems assume never move unexpectedly.
- Dynamic LA57 support means both 4-level and 5-level cases must remain correct from the same source definitions.

## Test/Build Signals
- Coverage should include LA57-capable and LA57-disabled x86-64 builds, plus KMSAN and randomized-memory variants.
