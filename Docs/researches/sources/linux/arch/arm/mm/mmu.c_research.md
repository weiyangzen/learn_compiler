# Research: sources/linux/arch/arm/mm/mmu.c

## Purpose
- Owns ARM page-table and memory-type construction for the kernel: cache policy setup, mem-type encoding, fixmap/page-table allocation, early and late mapping creation, lowmem/device map layout, and related boot parameters.

## Important APIs/Data Structures
- Boot-parameter and policy helpers `init_default_cache_policy`, `early_cachepolicy`, `early_nocache`, `early_nowrite`, `early_ecc`, and `noalign_setup`.
- Memory-type data `mem_types[]`, `pgprot_user`, `pgprot_kernel`, `top_pmd`, and helpers like `phys_mem_access_prot`.
- Page-table alloc/map builders `arm_pte_alloc`, `alloc_init_pte/pmd/pud/p4d`, `create_36bit_mapping`, `__create_mapping`, `create_mapping`, `create_mapping_late`, `iotable_init`, and `vm_reserve_area_early`.
- Boot layout and init routines `early_fixmap_init`, `build_mem_type_table`, `prepare_page_table`, `devicemaps_init`, `kmap_init`, `map_lowmem`, and `map_kernel`.

## Control Flow
- The file starts by parsing early kernel parameters that influence cache policy, write buffering, and ECC so the C-built page tables match the assumptions of the very early assembly page tables.
- `build_mem_type_table` derives descriptor encodings for every ARM memory type based on CPU architecture, TEX remapping, shared-bit state, LPAE, and selected cache policy, then seeds `pgprot_user`/`pgprot_kernel` and the generic `protection_map`.
- Page-table builders allocate intermediate levels from memblock early or pagetable allocator later, choosing section/supersection mappings whenever alignment and descriptor capabilities allow, and otherwise falling back to PTE mappings.
- Later boot helpers reserve fixmap/vmalloc regions, build device mappings, map lowmem and the kernel image, initialize kmap/top-level PTE scratch space, and expose helpers other subsystems use for additional static or late mappings.

## Dependencies
- Depends on a wide slice of ARM architecture state: cp15/cachetype/cputype, page-table allocators, fixmap, KASAN definitions, machine map descriptors, PCI hooks, and local `fault.h`/`mm.h`.
- Interacts with memblock, vmalloc, filesystem-backed phys access, and generic protection-map infrastructure.

## Integration Points
- Foundational to nearly every other file in `arch/arm/mm`: `ioremap.c` consumes its mem-type table, `init.c` depends on the established layout, `kasan_init.c` layers shadow mappings on top, and DMA remap logic reuses its mapping machinery.
- Bridges early assembly boot to the generic Linux MM by producing the kernel’s initial and late page tables.

## Risks
- This is the central ARM MM bring-up file; errors here can break boot, corrupt page attributes globally, or create CPU-specific cache/TLB alias hazards.
- The code handles many architecture forks (ARMv4/v5/v6/v7, LPAE, TEX remap, 36-bit supersections, SMP differences). A change that is valid for one path can silently invalidate another.
- Cache policy consistency with the head.S mappings is explicitly critical; violating it can produce undefined TLB behavior before the kernel is fully up.

## Test/Build Signals
- Build/runtime behavior varies with `CONFIG_CPU_CP15`, `CONFIG_ARM_LPAE`, `CONFIG_ARM_DMA_MEM_BUFFERABLE`, `CONFIG_KASAN`, `CONFIG_PCI`, and many ARM CPU family options.
- Boot logs include cache-policy warnings, memory-policy info, and mapping-alignment warnings. Runtime failures often appear very early as mapping faults or incorrect device/RAM attributes.
