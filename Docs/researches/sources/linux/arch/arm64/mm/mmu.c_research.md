# Research: sources/linux/arch/arm64/mm/mmu.c

## Purpose
This is the central ARM64 kernel page-table management file. It constructs kernel mappings, manages live page-table updates, controls linear-map granularity, supports KPTI and idmap transitions, coordinates KFENCE and hotplug mapping behavior, exposes direct-map permission changes, and provides several architecture MM helpers used throughout boot and runtime.

## Important APIs/Data Structures
- Core mapping builders: `__create_pgd_mapping*()`, `alloc_init_p4d()/pud()/pmd()/cont_pte()`, `create_mapping_noalloc()`, `create_pgd_mapping()`.
- Safety and update primitives: `pgattr_change_is_safe()`, `set_swapper_pgd()`, `update_mapping_prot()`, `split_kernel_leaf_mapping()`, `range_split_to_ptes()`.
- Boot mapping and layout: `map_mem()`, `create_idmap()`, `paging_init()`, `mark_rodata_ro()`, `mark_linear_text_alias_ro()`, `declare_kernel_vmas()`.
- KPTI and idmap coordination: `idmap_kpti_bbml2_flag`, `linear_map_requires_bbml2`, `kpti_install_ng_mappings()`, `__cpu_replace_ttbr1()`.
- Hotplug/vmemmap support: `arch_add_memory()`, `arch_remove_memory()`, `vmemmap_populate()`, `vmemmap_free()`, `arch_get_mappable_range()`.
- Protection modification APIs: `ptep_modify_prot_start()`, `ptep_modify_prot_commit()`, `modify_prot_start_ptes()`, plus exported huge/block helpers like `pmd_set_huge()` and `pud_set_huge()`.
- Concurrency state: `swapper_pgdir_lock`, `fixmap_lock`, `pgtable_split_lock`, and the static key `arm64_ptdump_lock_key`.

## Control Flow
- Early boot builds kernel mappings bottom-up: mapping helpers allocate page tables, prefer block or contiguous entries when allowed, and use fixmap windows to populate tables safely.
- `map_mem()` maps the full linear region, temporarily excludes kernel text/rodata from the writable linear map, optionally forces page granularity, and integrates KFENCE pool mapping.
- `paging_init()` finalizes boot mappings by mapping memory, enabling memblock resize, creating the idmap, and declaring kernel VMAs.
- Protection tightening happens later through `mark_rodata_ro()` and `mark_linear_text_alias_ro()`.
- Runtime permission changes rely on `pgattr_change_is_safe()` and sometimes `split_kernel_leaf_mapping()` so a single-page update does not mutate a live block/contiguous entry unsafely.
- When BBML2 is unavailable but page granularity is required, `linear_map_maybe_split_to_ptes()` coordinates all CPUs through `stop_machine()` and idmap code so CPU0 can repaint the linear map safely.
- KPTI setup may later rewrite global kernel mappings to non-global through another stop-machine idmap-assisted pass.
- Memory hotplug creates or removes linear-map and vmemmap mappings, then frees now-empty page-table levels.
- User PTE protection updates and TTBR1 replacement have dedicated helpers that preserve erratum workarounds and avoid conflicting live TLB state.

## Dependencies
- Nearly every ARM64 MM primitive: fixmaps, page-table macros, TLB flushing, MMU context, KASAN, KFENCE, page walking, stop-machine, hotplug, memblock, and section symbols.
- Assembly companions in `proc.S` for TTBR1 replacement, KPTI rewriting, and waiting during split operations.
- Direct-map policy helpers such as `can_set_direct_map()` from `pageattr.c` influence granularity decisions.

## Integration Points
- This file is the architecture backend for kernel mapping creation used during boot, module trampoline mapping, KFENCE, KASAN, and memory hotplug.
- It cooperates with `pageattr.c` by making single-page protection changes possible only after splitting larger linear-map leaves.
- It synchronizes with `ptdump.c` using `arm64_ptdump_lock_key` and `init_mm.mmap_lock` so live page-table dumps do not race freed tables.
- It exposes helpers consumed by generic MM, HugeTLB, direct-map management, and user protection update paths.

## Risks
- The file mixes boot-only and runtime mapping logic; ordering mistakes can create writable aliases or inconsistent idmap/swapper state.
- Live splitting of block and contiguous mappings is architecture-sensitive and interacts with BBML2 support, CPU capability finalization, and TLB semantics.
- KPTI and TTBR1 replacement paths execute under strict exception-masking assumptions; subtle regressions may only appear on specific boot CPU / secondary CPU combinations.
- Memory hotplug removal explicitly rejects ranges that would split kernel linear-map or vmemmap leaves; relaxing that without redesign would be unsafe.
- The code relies heavily on `BUG_ON`, `VM_BUG_ON`, and stop-machine synchronization, so failures are often fatal rather than recoverable.

## Test/Build Signals
- Many compile-time guards exist through `BUILD_BUG_ON()` and config-gated branches for VA52, LPA2, KPTI, KFENCE, and hotplug.
- Boot/runtime milestones include `paging_init()`, `core_initcall(map_entry_trampoline)`, and `early_initcall(prevent_memory_remove_init)`.
- Warnings and panics are explicit for failed page-table allocation, failed linear-map splitting, bad hot-remove requests, and impossible mapping updates.
- Exported or widely consumed entry points include `phys_mem_access_prot`, `kimage_voffset`, `pmd_set_huge`, `pud_set_huge`, and `__cpu_replace_ttbr1`, making link-time usage broad.
