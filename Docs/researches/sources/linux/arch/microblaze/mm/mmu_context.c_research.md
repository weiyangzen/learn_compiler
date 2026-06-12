# Research: sources/linux/arch/microblaze/mm/mmu_context.c

## Purpose
Manages address-space context IDs for the MicroBlaze MMU.

## Important APIs/Data Structures
Owns `next_mmu_context`, `context_map[]`, `nr_free_contexts`, and `context_mm[]`. Exposes `mmu_context_init()` and `steal_context()`.

## Control Flow
Initialization reserves context 0 for the kernel, marks all user contexts from `FIRST_CONTEXT` onward free, sets the next context pointer, and initializes the free-count atomic. `steal_context()` chooses the current `next_mmu_context`, normalizes it to stay above the kernel-reserved range, flushes the victim MM’s TLB entries, and destroys the old context so it can be reused.

## Dependencies
Depends on `asm/mmu_context.h`, TLB flush helpers, and context-destruction helpers defined elsewhere.

## Integration Points
Called during early MMU bring-up in `mm/init.c`, then used by later context-allocation code in the wider MicroBlaze MM implementation.

## Risks
This is a simple replacement policy, not LRU. Under context pressure it may churn active address spaces more than necessary.

## Test/Build Signals
Build signal is inclusion in the MM object list. Runtime signal is stable multi-process MMU behavior without context exhaustion failures.
