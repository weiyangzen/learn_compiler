# Research: sources/linux/arch/powerpc/mm/book3s32/tlb.c

## Purpose
Implements Book3S32 TLB flush helpers and, on hash MMU systems, makes sure matching hash page table entries are invalidated along with Linux page-table state.

## Important APIs/Data Structures
Important APIs are `hash__flush_range()`, `hash__flush_tlb_mm()`, `hash__flush_tlb_page()`, and `hash__flush_gather()`. The main data inputs are `mm->context.id`, PMD values, and the range data carried in `struct mmu_gather`.

## Control Flow
`hash__flush_range()` rounds the range to pages, walks PMDs, and calls `flush_hash_pages()` for populated PMDs. `hash__flush_tlb_mm()` iterates VMAs and flushes each range. `hash__flush_tlb_page()` flushes one address from either the target mm or `init_mm`, and `hash__flush_gather()` chooses between whole-mm and partial-range flushing based on gather state.

## Dependencies
Depends on generic MM iteration APIs, `asm/tlbflush.h`, `asm/tlb.h`, and the assembler `flush_hash_pages()` routine from `hash_low.S`.

## Integration Points
This is the C-level invalidation layer that bridges core MM events to the low-level hash-page invalidation machinery.

## Risks
Correctness depends on the flush granularity matching Linux page-table state exactly. Missing a PMD or choosing the wrong mm context would leave stale translations in the combined TLB/hash structure.

## Test/Build Signals
Built only for hash-based Book3S32 configurations through the local Makefile. No standalone self-test is present in the listed subset.
