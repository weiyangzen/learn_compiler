# Research: sources/linux/arch/powerpc/include/asm/book3s/32/tlbflush.h

## Purpose
Provides TLB flush wrappers for classic 32-bit Book3S CPUs. It hides whether the CPU uses a hash table or a simple full/local TLB invalidation path.

## Important APIs/Data Structures
Important APIs are `hash__flush_tlb_mm()`, `hash__flush_tlb_page()`, `hash__flush_range()`, `hash__flush_gather()`, `_tlbie()`, `_tlbia()`, and inline wrappers like `tlb_flush()`, `flush_tlb_mm()`, `flush_tlb_page()`, `flush_tlb_range()`, and kernel/local variants.

## Control Flow
Inline wrappers branch on `mmu_has_feature(MMU_FTR_HPTE_TABLE)`: hash-capable CPUs call the hash-specific flush routines, while non-hash CPUs either invalidate one address with `_tlbie` or the full TLB with `_tlbia`. `tlb_flush()` also special-cases 603-class behavior by falling back to full invalidation when no hash table exists.

## Dependencies
Depends on MMU feature detection, out-of-line hash flush implementations, and optional SMP `_tlbie` implementation differences.

## Integration Points
Integrated into generic MM TLB teardown paths and page protection changes for PPC32 Book3S. It is the architecture-specific layer beneath `mmu_gather` and page fault/mprotect invalidation.

## Risks
Using a local single-page invalidation where a broader flush is required could leave stale translations. The split between hash and non-hash CPUs makes config/runtime testing important because some branches may be rarely exercised.

## Test/Build Signals
Build signal is successful linkage of hash flush symbols on relevant configs. Runtime signals are correct mprotect/unmap behavior and absence of stale translation bugs on both hash and non-hash PPC32 CPUs.
