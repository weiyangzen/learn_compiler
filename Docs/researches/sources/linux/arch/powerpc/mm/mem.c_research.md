# Research: sources/linux/arch/powerpc/mm/mem.c

## Purpose
Contains common PowerPC memory-topology, hotplug, zone-limit, `/dev/mem`, and execmem setup code after the MMU is live.

## Important APIs and Data Structures
- Major entry points include `arch_create_linear_mapping()`, `arch_remove_linear_mapping()`, `arch_add_memory()`, `arch_remove_memory()`, `mem_topology_setup()`, `arch_zone_limits_init()`, `paging_init()`, `arch_mm_preinit()`, `free_initmem()`, `devmem_is_allowed()`, and `execmem_arch_setup()`.
- State includes `memory_limit`, `linear_mapping_mutex`, and `execmem_info`.
- Weak hooks `create_section_mapping()` and `remove_section_mapping()` are provided for architecture variants to implement actual linear-map manipulation.

## Control Flow
Hotplug paths create/remove linear mappings under `linear_mapping_mutex`, then call generic page hotplug helpers and update `max_pfn`, `max_low_pfn`, and `high_memory`. Non-NUMA setup computes PFN bounds from memblock and marks holes as nosave; later `paging_init()` logs RAM layout, establishes highmem fixmaps, computes DMA zone limits, and finalizes nosave ranges.

`arch_mm_preinit()` reserves CMA pools for fadump/kdump/KVM/hugetlb, initializes SWIOTLB when configured, calls `kasan_late_init()`, and performs an e500-specific TLB CAM initialization shortcut for UP builds. The execmem setup path preallocates page tables where needed and returns architecture range/protection policy for executable and module memory.

## Dependencies
Depends on memblock, hotplug, NUMA, DMA, SWIOTLB, execmem, ftrace, KASAN, KVM, fadump, kdump, and architecture MM hooks declared in `mmu_decl.h`.

## Integration Points
This file bridges generic memory management with PowerPC-specific mapping details. Memory hotplug code, zone setup, `/proc/iomem`, `/dev/mem`, module allocation, and initmem freeing all route through here.

## Risks
The weak mapping hooks mean correctness depends on subarchitectures implementing create/remove section mappings consistently with generic hotplug expectations. Execmem ranges are also architecture-sensitive; a wrong branch-distance window or protection selection would break modules or kprobes.

## Test and Build Signals
Contains `subsys_initcall(add_system_ram_resources)` and exports `__phys_mem_access_prot` plus `walk_system_ram_range`. Behavior varies with `CONFIG_MEMORY_HOTPLUG`, `CONFIG_NUMA`, `CONFIG_STRICT_DEVMEM`, `CONFIG_EXECMEM`, and `CONFIG_SWIOTLB`.
