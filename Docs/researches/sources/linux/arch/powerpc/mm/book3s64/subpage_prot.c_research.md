# Research: sources/linux/arch/powerpc/mm/book3s64/subpage_prot.c

## Purpose
Implements the hash-MMU-only subpage protection syscall for ppc64, allowing user space to apply extra 2-bit access restrictions to 4K subpages within 64K pages.

## Important APIs and Data Structures
- Public surface is `SYSCALL_DEFINE3(subpage_prot, ...)` plus cleanup helper `subpage_prot_free()`.
- State is stored in `struct subpage_prot_table`, which contains `low_prot`, `protptrs`, and `maxaddr` arrays indexed by multi-level subpage lookup geometry.
- Internal helpers include `hpte_flush_range()`, `subpage_prot_clear()`, and THP-splitting walk ops under `CONFIG_TRANSPARENT_HUGEPAGE`.

## Control Flow
The syscall rejects radix mode, invalid alignment, hugepage-only ranges, and bad user buffers before taking `mmap_write_lock()`. It lazily allocates the per-MM subpage table, marks affected VMAs `VM_NOHUGEPAGE`, copies subpage maps from userspace into the table, and flushes existing HPTE-backed PTE state so hash translations reflect the tighter permissions.

Passing `map == NULL` takes the clear path instead: zero the stored protection values for the selected range and invalidate corresponding hash translations. `subpage_prot_free()` tears down all allocated low and high-level arrays on MM destruction.

## Dependencies
Depends on page-table walking, hugetlb checks, PTE update helpers, user-copy validation, and hash-MMU context accessors. THP integration uses `walk_page_vma()` and `split_huge_pmd()` to ensure huge mappings do not hide subpage restrictions.

## Integration Points
This file plugs into per-MM context teardown and the architecture syscall layer. It matters only on hash Book3S64 systems; radix kernels return `-ENOENT` immediately and bypass all data structure allocation.

## Risks
The feature is tightly coupled to hash HPTE invalidation semantics, so stale translations are a primary correctness risk. The code also allocates multi-level sparse metadata under `mmap_lock`, and mistakes in range accounting or `maxaddr` tracking could leak pages or leave subpage restrictions partially applied.

## Test and Build Signals
Presence of the syscall and THP-specific walk ops are the main signals. Runtime behavior is explicitly gated by `radix_enabled()` and `CONFIG_TRANSPARENT_HUGEPAGE`.
