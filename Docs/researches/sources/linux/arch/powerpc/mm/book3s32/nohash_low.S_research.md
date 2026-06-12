# Research: sources/linux/arch/powerpc/mm/book3s32/nohash_low.S

## Purpose
Provides low-level TLB invalidation routines for 603-class Book3S32 systems that do not use the hash page table implementation.

## Important APIs/Data Structures
Important exported entry points are `_tlbie` and `_tlbia`. The code also uses `mmu_hash_lock` on SMP, explicit MSR save/restore, `tlbie`, `sync`, and `TLBSYNC` sequencing, plus physical-address conversion of the lock pointer.

## Control Flow
`_tlbie` invalidates one entry: it acquires the lock on SMP, disables interrupts and data translation, issues `tlbie`, synchronizes, clears the lock, restores MSR, and returns. `_tlbia` invalidates the entire 603 TLB by iterating 32 kernel-base pages and issuing `tlbie` for each.

## Dependencies
Depends on PowerPC assembly helpers, task CPU offsets, and SMP/real-mode conventions shared with the rest of the MMU code.

## Integration Points
This file is selected only for `CONFIG_PPC_BOOK3S_603` builds and complements the higher-level TLB/MMU code that decides when invalidation is needed.

## Risks
Because it manipulates MSR and serialization manually, any ordering error can cause hard-to-reproduce stale-translation bugs. The reuse of `mmu_hash_lock` outside the hash MMU naming context is another source of confusion for maintainers.

## Test/Build Signals
Build signal is the conditional object inclusion in `book3s32/Makefile`. No dedicated self-test exists in the listed subset.
