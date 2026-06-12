# Research: sources/linux/arch/arm/mm/ioremap.c

## Purpose
- Implements ARM physical-to-virtual I/O and memory remapping, including static mapping reuse, section/supersection mappings, vmalloc synchronization, executable remaps, and unmap teardown.

## Important APIs/Data Structures
- Static-mapping infrastructure `static_vmlist`, `find_static_vm_paddr`, `find_static_vm_vaddr`, and `add_static_vm_early`.
- Remap entry points `__arm_ioremap_caller`, `__arm_ioremap_pfn`, `ioremap`, `ioremap_cache`, `ioremap_wc`, `__arm_ioremap_exec`, `arch_memremap_wb`, and `iounmap`.
- Low-level helpers `ioremap_page`, `__check_vmalloc_seq`, `remap_area_sections`, `remap_area_supersections`, and `pci_remap_iospace`.

## Control Flow
- The file tracks early/static mappings in address order so later requests can reuse them instead of allocating a new vmalloc area.
- `__arm_ioremap_pfn_caller` validates alignment and memory type, tries static mapping reuse, rejects mismatched RAM remaps, allocates a vmalloc area, then chooses between supersections, sections, or PTE mappings depending on CPU/MMU constraints before flushing the vmap cache.
- `__check_vmalloc_seq` synchronizes per-mm kernel vmalloc page tables from `init_mm` using acquire/release ordering so tasks see new vmalloc/ioremap mappings.
- `iounmap` preserves static mappings, handles section-mapped teardown specially on classic non-SMP/non-LPAE ARM, and otherwise delegates to `vunmap`.

## Dependencies
- Depends on vmalloc, memblock, KASAN, ARM page-table allocators, cache/TLB flush helpers, MMU context sequencing, and machine memory-type definitions from `asm/mach/map.h` plus local `mm.h`.
- Cooperates with PCI support and optional early_ioremap setup.

## Integration Points
- Backs generic Linux `ioremap*` APIs on ARM and is referenced by PCI, driver probe code, early-console/debug mappings, and any subsystem that maps device registers or executable external memory.
- Uses mem-type rules built by `mmu.c` and static mapping metadata defined in `mm.h`.

## Risks
- Attribute mismatches when remapping RAM or devices are dangerous on ARMv6+ because the same physical page can become visible with conflicting cache semantics.
- The classic section/supersection fast paths are architecture- and topology-limited; changes there can introduce stale mappings visible only on certain non-SMP/non-LPAE systems.
- vmalloc-sequence synchronization must remain memory-order correct across CPUs and mm contexts.

## Test/Build Signals
- Build behavior depends on `CONFIG_ARM_LPAE`, `CONFIG_SMP`, `CONFIG_KASAN`, `CONFIG_PCI`, and PCI/PCMCIA consumers.
- Runtime signals include failed `ioremap` returns, warning splats on RAM remap attempts, stale vmalloc faults, or I/O register access crashes after map/unmap cycles.
