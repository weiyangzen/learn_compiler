# Research: sources/linux/arch/powerpc/include/asm/pte-walk.h

## Purpose
Provides lockless helpers for locating Linux PTEs in PowerPC page tables and for translating kernel vmap addresses to physical addresses in contexts that cannot take normal MM locks.

## Important APIs/data structures
The key interfaces are the external walker `__find_linux_pte()`, the checked wrapper `find_linux_pte()`, the `init_mm` convenience wrapper `find_init_mm_pte()`, and the real-mode-friendly translator `ppc_find_vmap_phys()`. The helper also propagates hugepage information through `is_thp` and `hshift`.

## Control flow
Callers invoke `find_linux_pte()` with interrupts disabled, the wrapper warns if IRQs are still enabled, then delegates to `__find_linux_pte()`. `ppc_find_vmap_phys()` specializes that flow to `init_mm`, extracts the PFN from the returned PTE, derives the effective page shift, and combines it with the virtual offset to reconstruct the physical address.

## Dependencies
The header depends on scheduler and MM globals such as `init_mm`, on `pte_t` and PTE helper macros, and on debug helpers like `VM_WARN()` and `WARN_ON()`. It assumes architecture-specific knowledge that `init_mm` page tables are not freed and do not use THP in the usual way.

## Integration points
It is used by low-level MM and real-mode code that needs to inspect kernel mappings without taking locks, especially in vmalloc or ioremap space. The helper bridges generic page-table data with PowerPC-specific early or low-level contexts.

## Risks
The API is intentionally lockless and expects IRQs to be disabled, so using it in normal concurrent MM contexts is unsafe. Hugepage handling also depends on the caller respecting `hshift`, and the debug checks only catch some classes of misuse.

## Test/build signals
Build confidence comes from MM-enabled PowerPC kernels and DEBUG_VM configurations compiling the wrapper logic. Runtime confidence requires correct address translation for vmalloc and ioremap ranges and no warnings about IRQ state or impossible hugepage outcomes.
