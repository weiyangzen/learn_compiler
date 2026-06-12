# Research: sources/linux/arch/powerpc/include/asm/nohash/32/pte-8xx.h

## Purpose
Defines the 8xx-specific PTE/PMD encoding and inline mutation helpers for a software-tablewalk MMU that mirrors real TLB fields directly in the page tables.

## Important APIs/data structures
- `_PAGE_*`, `_PMD_*`, and `_PAGE_BASE*` macros encode validity, cache mode, ASID bypass, huge-page state, and software permission bits.
- Inline helpers `pte_wrprotect()`, `pte_read()`, `pte_write()`, `pte_mkwrite_novma()`, `pte_mkhuge()`, `ptep_set_wrprotect()`, and `__ptep_set_access_flags()` implement permission changes.
- `__pte_leaf_size()`, `ptep_is_8m_pmdp()`, `number_of_cells_per_pte()`, `__pte_update()`, and `pte_update()` handle replicated cells for 16K, 512K, and 8M mappings.
- Optional `ptep_get()` reconstructs a 16K PTE from four replicated cells.

## Control flow
Permission changes flow through `pte_update()`, which computes how many hardware cells represent the logical mapping and writes every replica. Access-flag updates then flush the TLB for the touched address.

## Dependencies
Depends on `asm/pgtable-masks.h`, size constants like `SZ_4K`/`SZ_8M`, and external helpers `pmd_off()`, `pte_offset_kernel()`, and `flush_tlb_page()`.

## Integration points
Used by 32-bit nohash paging under `CONFIG_PPC_8xx`. It sits on the hot path for fault handling, huge kernel mappings, write-protect operations, and young/dirty updates.

## Risks
This header encodes several non-obvious replication rules. Bugs here can partially update only some backing cells, especially for 8M PMD-backed mappings or 16K replicated entries.

## Test/build signals
Signals include 8xx builds for 4K and 16K pages, plus runtime exercise of huge mappings, write-protect transitions, and TLB flushes after access-flag changes.
