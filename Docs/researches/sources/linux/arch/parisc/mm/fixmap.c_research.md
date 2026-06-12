# Research: sources/linux/arch/parisc/mm/fixmap.c

## Purpose
Implements PARISC fixmap updates by installing or clearing a single kernel PTE in the preallocated fixmap range and flushing the affected TLB entry.

## Important APIs/Data Structures
Exported routines: `set_fixmap()` and `clear_fixmap()`.
Important helpers and data: `enum fixed_addresses`, `__fix_to_virt()`, `pgd_offset_k()`, `pte_offset_kernel()`, `virt_to_kpte()`, `init_mm`, and `PAGE_KERNEL_RWX`.

## Control Flow
`set_fixmap()` translates the fixmap index into a virtual address, walks the kernel page tables down to the PTE level, writes a PTE mapping the supplied physical address, and flushes the single-page kernel TLB range.
`clear_fixmap()` locates the existing fixmap PTE, warns if it is already empty, clears it, and flushes the same TLB range.

## Dependencies
Direct includes: `<linux/kprobes.h>`, `<linux/mm.h>`, `<asm/cacheflush.h>`, and `<asm/fixmap.h>`.
The functions rely on fixmap page tables already being allocated by `fixmap_init()` in `init.c`.

## Integration Points
These routines are the runtime mutators for the fixmap area that `paging_init()` prebuilds. Other PARISC code can use them for temporary or special-purpose kernel mappings without allocating general vmalloc space.

## Risks
The code assumes the fixmap page tables already exist and maps with a broad `PAGE_KERNEL_RWX` protection, so misuse could create writable executable aliases. Because it edits live kernel mappings, stale TLB handling would be dangerous.

## Test/Build Signals
Build signal: compile success with generic page-table helpers and fixmap definitions.
Behavioral signals: successful temporary mappings through fixmap users and no warnings from `clear_fixmap()` during normal mapping lifecycles.
