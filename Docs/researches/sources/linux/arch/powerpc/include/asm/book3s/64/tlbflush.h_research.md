# Research: sources/linux/arch/powerpc/include/asm/book3s/64/tlbflush.h

## Purpose
Top-level PPC64 Book3S TLB flush wrapper that dispatches between hash and radix invalidation semantics. It also centralizes permission-upgrade flush policy for normal and huge mappings.

## Important APIs/Data Structures
Important APIs are `tlbiel_all()`, `tlbiel_all_lpid()`, `flush_pmd_tlb_range()`, `flush_pud_tlb_range()`, `flush_hugetlb_tlb_range()`, `flush_tlb_range()`, kernel/local/page/mm flush wrappers, `flush_tlb_fix_spurious_fault()`, `pte_needs_flush()`, `huge_pmd_needs_flush()`, and `cputlb_use_tlbie()`.

## Control Flow
Most wrappers branch on `radix_enabled()` and either call radix-specific routines or the hash equivalent. The flush-policy helpers compare old/new PTE bits, treat hash mode conservatively, and in radix mode suppress flushes only for safe reference/change/access-authority upgrades described in the ISA comment block.

## Dependencies
Depends on both `tlbflush-hash.h` and `tlbflush-radix.h`, MM types, notifier infrastructure, and a large set of page-table bit definitions from the pgtable layer.

## Integration Points
Integrated directly into generic MM TLB APIs for PPC64, as well as hugepage and permission-update logic. It is where architecture-neutral callers meet the two PPC64 translation modes.

## Risks
Flush omission bugs here can create stale translations or spurious faults, while over-flushing can cause severe performance loss. The mixed hash/radix logic and detailed permission-upgrade exception rules make this header especially sensitive.

## Test/Build Signals
Build signals are wide successful MM compilation across hash and radix configs. Runtime signals are correct mprotect/unmap/hugetlb behavior and no stale TLB state after page-table changes.
