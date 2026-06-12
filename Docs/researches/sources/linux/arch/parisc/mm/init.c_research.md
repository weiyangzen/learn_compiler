# Research: sources/linux/arch/parisc/mm/init.c

## Purpose
Implements PARISC memory initialization: physical memory discovery ingestion, memblock setup, page-table construction, fixmap and gateway setup, kernel permission remapping, BTLB setup, space-ID allocation/recycling, TLB flush coordination, and execmem layout definition.

## Important APIs/Data Structures
Major routines: `setup_bootmem()`, `mem_init()`, `paging_init()`, `pagetable_init()`, `gateway_init()`, `fixmap_init()`, `set_kernel_text_rw()`, `free_initmem()`, `mark_rodata_ro()`, `alloc_sid()`, `free_sid()`, `flush_tlb_all()`, and `execmem_arch_setup()`.
Key global data: `pmem_ranges[]`, `npmem_ranges`, `sysram_resources[]`, `swapper_pg_dir`, `pg0`, optional `pmd0`, `parisc_vmalloc_start`, and the SID bitmaps `space_id[]` / `dirty_space_id[]`.
Important constants and helpers: `MAX_MEM`, `MAX_GAP`, `VM_MAP_OFFSET`, `NR_SPACE_IDS`, `RECYCLE_THRESHOLD`, and `map_pages()`.

## Control Flow
Early boot uses `setup_bootmem()` to sort physical ranges, optionally collapse large gaps, apply `mem=` limits, add/reserve memblocks, reserve kernel/initrd/PDC regions, and register system RAM resources. `paging_init()` then calls `pagetable_init()`, `gateway_init()`, and `fixmap_init()` to build the initial kernel virtual layout and start from a known cache/TLB state.
Later paths manage kernel permissions and lifecycle: `set_kernel_text_rw()`, `free_initmem()`, and `mark_rodata_ro()` remap the kernel with stricter protections after boot. Separate control paths allocate BTLB entries on older CPUs, maintain reusable space IDs with `alloc_sid()` / `free_sid()`, recycle them during `flush_tlb_all()`, and publish architecture-specific executable-memory ranges through `execmem_arch_setup()`.

## Dependencies
Direct includes span core MM, memblock, initrd, sparsemem, execmem, and many PARISC-specific headers for page tables, TLBs, sections, chassis control, and firmware data.
The file depends on firmware-populated `pmem_ranges[]`, generic memblock/resource infrastructure, architecture TLB/cache flush helpers, and CPU-type information for BTLB and mapping layout decisions.

## Integration Points
This file is the PARISC MM bootstrap hub. Generic kernel boot calls into `paging_init()` and `mem_init()`, while later subsystems depend on its vmalloc/fixmap layout, kernel permission transitions, space-ID allocator, and TLB flush implementation.
It also coordinates with `fixmap.c`, `fault.c`, hugepage support, and execmem consumers by setting up the page-table environment they assume exists.

## Risks
The file spans early boot, live page-table mutation, and architecture-specific address-space management, so changes can fail very early or only under rare SMP/TLB-pressure conditions. The SID recycling logic is concurrency-sensitive, and the permission-remapping code must keep instruction/data/TLB coherency correct while modifying executable mappings.

## Test/Build Signals
Build signal: successful PARISC kernel link with the expected page-table level configuration and optional execmem support.
Behavioral signals: clean boot memory logs, correct vmalloc/fixmap setup, stable TLB behavior under process churn, successful freeing of init memory, and no regressions in strict RWX or execmem-enabled configurations.
