# Research: sources/linux/arch/loongarch/mm/pageattr.c

## Purpose
This file implements LoongArch kernel page-attribute changes by walking kernel page tables and toggling permission bits on leaf entries. It also provides helpers for direct-map validity changes and for checking whether a kernel page is currently present.

## Important APIs/data structures
- `set_memory_x()`, `set_memory_nx()`, `set_memory_ro()`, `set_memory_rw()`.
- `set_direct_map_default_noflush()`, `set_direct_map_invalid_noflush()`, `set_direct_map_valid_noflush()`.
- `kernel_page_present(struct page *page)`.
- Internal walker `__set_memory(...)` and `struct pageattr_masks`.
- `pageattr_ops`: `mm_walk_ops` table for walking kernel mappings.

## Control flow
- Callers select a set/clear mask pair and invoke `__set_memory()`.
- `__set_memory()` locks `init_mm` for writing, walks the kernel page-table range, updates any leaf PGD/P4D/PUD/PMD/PTE entries by masking bits, unlocks, then flushes the kernel TLB for the range.
- Public `set_memory_*()` helpers ignore addresses below `vm_map_base`, effectively skipping direct-mapped low aliases.
- `kernel_page_present()` walks the kernel page tables, returning true at the first present leaf level or final present PTE.
- Direct-map helpers reuse `__set_memory()` to restore `PAGE_KERNEL` or clear `_PAGE_PRESENT | _PAGE_VALID`.

## Dependencies
- Generic page-table walking from `linux/pagewalk.h`.
- LoongArch memory-attribute bit definitions from `asm/set_memory.h`.
- TLB flush helpers.
- `memblock_is_memory()` for low direct-map addresses.

## Integration points
- Used by execmem, module text management, strict RWX, and memory debugging features that need permission flips.
- Direct-map validity toggles are relevant to memory hot-remove, debugging, or hardening paths.

## Risks
- The same masking logic is applied at every leaf level; page-bit semantics must remain consistent across huge and base mappings.
- Addresses below `vm_map_base` are silently treated as unchanged in public helpers, which may surprise callers expecting direct-map manipulation there.
- TLB flushing is kernel-range-wide after each operation, so high-frequency callers could pay a noticeable cost.

## Test/build signals
- Runtime signals: execute permissions, read-only transitions, and direct-map invalidation should take effect immediately after TLB flush.
- Build signal: successful registration of `mm_walk_ops` over all configured page-table levels.
