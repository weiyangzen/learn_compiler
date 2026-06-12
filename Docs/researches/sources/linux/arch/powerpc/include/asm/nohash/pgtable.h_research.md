# Research: sources/linux/arch/powerpc/include/asm/nohash/pgtable.h

## Purpose
Defines common nohash PTE manipulation semantics above the 32-bit and 64-bit subheaders, including generic update logic, access-flag helpers, permission tests, and kernel protection presets.

## Important APIs/data structures
- Protection presets `PAGE_KERNEL*` and `_PAGE_CHG_MASK` are built here.
- `pte_update()` is the central primitive for rewriting valid PTEs, including hugepage replication and 44x icache-flush tracking.
- `ptep_test_and_clear_young()`, `ptep_set_wrprotect()`, `ptep_get_and_clear()`, `pte_clear()`, and `__ptep_set_access_flags()` provide common mutation helpers.
- Generic flag accessors include `pte_mkwrite_novma()`, `pte_mkdirty()`, `pte_mkyoung()`, `pte_wrprotect()`, `pte_mkexec()`, `pte_write()`, `pte_dirty()`, `pte_special()`, `pte_none()`, `pte_present()`, `pte_read()`, and `pte_access_permitted()`.

## Control flow
Most runtime PTE changes funnel through `pte_update()`, which calculates leaf size, updates all cells for huge mappings, optionally marks 44x icache state dirty, and enforces page-table locking for normal pages. Higher-level helpers are thin wrappers around that primitive.

## Dependencies
Depends on either `asm/nohash/64/pgtable.h` or `asm/nohash/32/pgtable.h`, plus `linux/page_table_check.h`, `flush_tlb_page()`, `is_kernel_addr()`, and MMU page-size constants.

## Integration points
This is the shared nohash pgtable surface included by the top-level `asm/pgtable.h`. Generic mm code calls these helpers for accessed/dirty/write/exec transitions and PTE validity checks.

## Risks
Because it centralizes mutation semantics, mistakes here affect every nohash mapping update. The hugepage replication logic and 44x executable-user icache tracking are the most architecture-sensitive pieces.

## Test/build signals
Signals include nohash builds across 32-bit and 64-bit variants, page-table-check coverage for clears, and runtime tests of young/dirty/write-protect/exec transitions.
