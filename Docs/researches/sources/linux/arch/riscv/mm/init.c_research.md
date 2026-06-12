# Research: sources/linux/arch/riscv/mm/init.c

## Purpose
Implements RISC-V early memory initialization, kernel page-table creation, linear mapping setup, VM layout reporting, crashkernel reservation, execmem range setup, and memory hotplug mapping add/remove support.

## Important APIs/data structures
- Global layout state: `kernel_map`, `satp_mode`, `phys_ram_base`, `new_vmalloc[]`, page-table enable flags, and early DTB pointers.
- Early boot entry points `arch_mm_preinit()`, `paging_init()`, `misc_mem_init()`, `pgtable_cache_init()`.
- Mapping builders `create_pgd_mapping()` and the level-specific `create_*_mapping()` helpers.
- Boot helpers `setup_bootmem()`, `set_satp_mode()`, `create_kernel_page_table()`, `create_linear_mapping_page_table()`, `setup_vm_final()`.
- Memory hotplug helpers `arch_add_memory()`, `arch_remove_memory()`, and `vmemmap_free()`.

## Control flow
- Early parameter handling can cap physical memory via `mem=`.
- `setup_bootmem()` reserves kernel, initrd, DT, and reserved-memory regions, computes RAM limits, and establishes the linear-mapping base.
- Page-table setup proceeds through early/fixmap/late allocator modes while creating kernel, FDT, and linear mappings at the best supported granularity.
- `paging_init()` finalizes bootmem and VM setup, then permits memblock resize.
- Later init paths run NUMA/memtest/crashkernel setup and preallocate kernel page-table pages for vmalloc/modules/hotplug-sensitive areas.
- Hotplug add/remove paths create or tear down linear mappings and vmemmap storage, flushing TLBs as needed.

## Dependencies
- Memblock, FDT/ACPI, KASAN, NUMA, crashkernel, hugetlb, execmem, page-table and TLB helpers, and sparse vmemmap support.

## Integration points
- This is the architecture’s main bridge between very early boot and the generic MM subsystem.
- Other files in this set depend on exported globals such as `satp_mode`, `phys_ram_base`, and page-table enable flags.

## Risks
- Early mapping code runs before the full allocator and must maintain strict ordering between reserved-memory discovery and allocations.
- SATP mode / page-table-level selection on RV64 directly constrains virtual layout and hotplug behavior.
- Memory hotplug remove paths are intricate because they recursively tear down multi-level mappings and optionally free vmemmap backing.

## Test/build signals
- Boot-time signals include a sane virtual memory layout printout, successful early page-table activation, correct direct-map sizing, and stable crashkernel/NUMA/initrd reservation.
- Runtime signals include functioning vmalloc/module mappings, memory hotplug add/remove correctness, and execmem range availability.
