# Research: sources/linux/arch/powerpc/mm/nohash/e500_hugetlbpage.c

## Purpose
Adds e500/Book3E-specific hugetlb preload behavior by inserting user hugepage translations into TLB1/CAM entries during fault completion.

## Important APIs and Data Structures
- Public entry points are `__update_mmu_cache()` and `flush_hugetlb_page()`.
- Internal helpers `tlb1_next()`, `book3e_tlb_lock()`, `book3e_tlb_unlock()`, `book3e_tlb_exists()`, and `book3e_hugetlb_preload()` manage CAM slot selection and serialization.
- Uses PACA `struct tlb_core_data` on 64-bit or per-CPU `next_tlbcam_idx` on 32-bit.

## Control Flow
When the generic fault path finishes installing a hugetlb PTE, `__update_mmu_cache()` detects hugetlb VMAs and calls `book3e_hugetlb_preload()`. That routine disables local IRQs, optionally acquires an SMT-safe lock, checks whether a matching TLB1 entry already exists, chooses the next CAM slot, derives MAS fields from the hugetlb PTE and VMA page size, writes the entry with `tlbwe`, then unlocks and restores interrupts.

`flush_hugetlb_page()` invalidates a hugepage mapping by calling the generic BookE TLB flush with the hugepage size encoded as TLB size.

## Dependencies
Depends on hugetlb core helpers, MAS/TLB Book3E definitions, PACA/per-CPU state, and PowerPC SMT feature detection.

## Integration Points
This file extends the generic `__update_mmu_cache()` contract for hugetlb VMAs on e500-class nohash systems. It is compiled only when both `CONFIG_PPC_E500` and `CONFIG_HUGETLB_PAGE` are enabled.

## Risks
The preload path runs with interrupts disabled and manipulates shared TLB1 state, so lock ordering and slot selection must be exact. Duplicate-entry detection is also critical; inserting an extra mapping for the same EA/PID could destabilize later replacement or flush behavior.

## Test and Build Signals
Build selection is conditional in the nohash `Makefile`. The file has separate 32-bit and 64-bit slot-allocation/locking logic, which are natural split points for architecture-specific testing.
