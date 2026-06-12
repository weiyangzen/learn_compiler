# Research: sources/linux/arch/microblaze/mm/pgtable.c

## Purpose
Implements page-table construction helpers, RAM linear mapping, and I/O remapping for MicroBlaze.

## Important APIs/Data Structures
Defines `ioremap_base`, `ioremap_bot`, `__ioremap()`, `ioremap()`, `iounmap()`, `map_page()`, `mapin_ram()`, `iopa()`, `pte_alloc_one_kernel()`, and `__set_fixmap()`.

## Control Flow
`__ioremap()` page-aligns the requested physical range, rejects remapping normal RAM after full memory init, chooses virtual space either from vmalloc or the early descending `ioremap_bot` window, normalizes page flags, and maps each page with `map_page()`. `map_page()` walks the kernel page-table levels, allocates a PTE page if necessary, installs the mapping, and invalidates the TLB entry after boot. `mapin_ram()` builds the kernel linear mapping over lowmem, choosing writable or execute/user-like permissions depending on whether the VA lies in kernel text. `iopa()` resolves a virtual address back to a physical address by walking PTEs in either `current->mm` or `init_mm`.

## Dependencies
Depends on generic page-table types, vmalloc, memblock, MMU/TLB helpers, and globals from `mm/init.c`.

## Integration Points
Used by early MMU init, fixmap setup, device `ioremap`, and any path that needs virtual-to-physical resolution for mapped addresses.

## Risks
The early-vs-late `ioremap` split and the RAM-remap guard are easy to get wrong. Mapping flags for kernel text are architecture-specific and directly affect execution permissions.

## Test/Build Signals
Runtime signals are successful early RAM mapping, functional `ioremap`, and warning logs if code attempts to remap RAM.
