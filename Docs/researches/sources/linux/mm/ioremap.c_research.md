# Research: sources/linux/mm/ioremap.c

## Purpose
`ioremap.c` provides generic helpers for mapping physical I/O memory into the kernel virtual address space and unmapping those mappings. Architectures may use these definitions directly or override the public `ioremap_prot` and `iounmap` symbols.

## Important APIs and Data Structures
The primary functions are `generic_ioremap_prot()`, optional exported `ioremap_prot()`, `generic_iounmap()`, and optional exported `iounmap()`. The implementation allocates a `struct vm_struct` with `__get_vm_area_caller()`, records `area->phys_addr`, maps pages with `ioremap_page_range()`, and frees failures with `free_vm_area()`.

## Control Flow
`generic_ioremap_prot()` first rejects calls before the slab allocator is available, zero-sized mappings, and physical address wraparound. It page-aligns the physical range while preserving the original offset, reserves virtual space in the `IOREMAP_START` to `IOREMAP_END` range with `VM_IOREMAP`, maps the physical pages with the requested protection, and returns the virtual address plus offset. `generic_iounmap()` page-aligns the passed I/O pointer and calls `vunmap()` only when `is_ioremap_addr()` confirms the address belongs to the ioremap area.

## Dependencies
The file depends on vmalloc, MM, I/O, export, and ioremap headers. It relies on the architecture or core MM to provide `IOREMAP_START`, `IOREMAP_END`, `ioremap_page_range()`, `is_ioremap_addr()`, and appropriate `pgprot_t` values.

## Integration Points
Device drivers and architecture code use `ioremap_prot()` to create uncached or otherwise specially protected mappings of MMIO regions. `iounmap()` tears those mappings down through vmalloc infrastructure. The public exports are only emitted if the architecture has not defined its own `ioremap_prot` or `iounmap`.

## Risks
Mapping before slab availability is rejected because vmalloc metadata allocation is required. Incorrect size or wraparound handling could map the wrong physical range. The returned pointer may be offset inside the first mapped page, so unmap must page-align. `generic_iounmap()` only unmaps addresses recognized as ioremap addresses; misuse with non-ioremap vmalloc addresses is intentionally ignored here.

## Test and Build Signals
Build signals include whether architecture headers override `ioremap_prot` or `iounmap`. Runtime signals are successful MMIO mappings, correct failure on invalid sizes or early calls, and absence of leaked vmalloc areas after unmap. Driver probe/remove paths typically exercise this code rather than a dedicated unit test.
