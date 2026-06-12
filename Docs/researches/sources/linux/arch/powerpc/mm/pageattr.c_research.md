# Research: sources/linux/arch/powerpc/mm/pageattr.c

## Purpose
- Implements the PowerPC backend for `set_memory_*()`-style kernel page-attribute changes.
- Provides a generic mechanism to flip permission and presence bits in existing kernel mappings and to coordinate the required TLB and ordering operations.

## Important APIs/Data Structures
- `change_memory_attr()` is the main exported entry point: it validates the range and delegates per-PTE updates through `apply_to_existing_page_range()`.
- `change_page_attr()` performs the actual bit transition for one PTE and covers RO/RW, executable/non-executable, and present/non-present transitions.
- `__kernel_map_pages()` is used by debug-pagealloc and KFENCE configurations to map or unmap kernel pages at runtime.

## Control Flow
- The caller supplies a start address, page count, and action constant such as `SET_MEMORY_RO` or `SET_MEMORY_NP`.
- Each visited PTE is updated atomically with `pte_update()` or the local `pte_update_delta()` wrapper, then optionally followed by `ptesync` on radix and always by `flush_tlb_kernel_range()` for the touched page.
- On Book3S64 hash MMU, the function rejects unsupported linear-map use because those translations are not represented in the Linux page table.

## Dependencies
- Depends on core page-table manipulation helpers from the PowerPC MM layer, `apply_to_existing_page_range()`, and runtime MMU mode checks like `radix_enabled()`.
- Integrates with debug-pagealloc and KFENCE through `__kernel_map_pages()`.

## Integration Points
- Used by strict kernel RWX and debug allocators to harden or invalidate kernel mappings after boot.
- Shares permission constants with `pgtable_32.c` and `pgtable_64.c`, which call `set_memory_*()` during text/rodata protection transitions.

## Risks
- The hash-MMU restriction is narrow and explicit; callers that hand it a linear-map address on hash Book3S64 get an error instead of a silent partial update.
- Correctness depends on matching the exact old/new bit masks for each action, especially preserving `DIRTY` where required.
- Frequent per-page TLB flushes make large attribute transitions potentially expensive.

## Test/Build Signals
- Build relevance comes from `CONFIG_PPC_BOOK3S_64`, `CONFIG_DEBUG_PAGEALLOC`, `CONFIG_KFENCE`, and radix versus hash runtime mode.
- The function returns `-EINVAL` for unsupported or obviously bad requests, which is the primary error signal exposed to callers.
- No file-local tests exist; validation is indirect through strict-RWX boot behavior and debug-pagealloc page poisoning/unpoisoning.
