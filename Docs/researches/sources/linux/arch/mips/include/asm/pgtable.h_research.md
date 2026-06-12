# Research: sources/linux/arch/mips/include/asm/pgtable.h

## Purpose
This is the top-level MIPS page-table interface consumed by generic MM code. It ties together 32-bit or 64-bit page-table geometry, page-protection presets, PTE manipulation helpers, cache synchronization, and hardware table-walker coordination.

## Important APIs/Data Structures
Important exports include `PAGE_SHARED`, `PAGE_KERNEL`, `PAGE_KERNEL_NC`, `PAGE_KERNEL_UNCACHED`, `ZERO_PAGE`, `pagetable_init`, `set_pte`, `pte_clear`, `set_ptes`, `pte_write`, `pte_dirty`, `pte_young`, `pte_wrprotect`, `pte_mkclean`, `pte_mkold`, `pte_mkwrite_novma`, `pte_mkdirty`, `pte_mkyoung`, `pgprot_noncached`, `pgprot_writecombine`, `ptep_set_access_flags`, and `pte_modify`. It also exposes globals such as `_page_cachable_default`, `empty_zero_page`, and `zero_page_mask`.

## Control Flow
Write-side control flow centers on `set_pte` and `pte_clear`. These helpers preserve the MIPS paired-entry global-bit rule by synchronizing with the buddy PTE when `_PAGE_GLOBAL` is set. `set_ptes` conditionally calls `__update_cache` before installing a run of entries if the PFN mapping changes. `htw_stop` and `htw_start` bracket updates when a hardware page-table walker is present so page-table mutations do not race with hardware fetches.

## Dependencies
The header includes either `asm/pgtable-32.h` or `asm/pgtable-64.h`, then layers on `asm/cmpxchg.h`, `asm/io.h`, `asm/pgtable-bits.h`, and `asm/cpu-features.h`. It relies on CPU feature flags such as `cpu_has_htw` and config branches for XPA, huge pages, and soft-dirty support.

## Integration Points
This file is the architectural MM contract for MIPS. Generic Linux MM calls into these helpers when installing or modifying mappings, building kernel page protections, and querying special PTE states.

## Risks
The main risks are subtle: paired global-bit maintenance, cache/TLB synchronization, and per-configuration differences between single-word and split-word PTE formats. Bugs here would typically manifest as hard-to-reproduce memory faults rather than obvious build failures.

## Test/Build Signals
Build signals include successful compilation under both 32-bit and 64-bit configurations and across XPA/soft-dirty/hugetlb options. Runtime signals include stable page faults, correct permission transitions, and coherent instruction/data cache behavior when remapping executable pages.
