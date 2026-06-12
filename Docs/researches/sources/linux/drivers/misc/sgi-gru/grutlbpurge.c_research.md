# Research: sources/linux/drivers/misc/sgi-gru/grutlbpurge.c

## Purpose

This file implements GRU TLB invalidation and MMU notifier support. It tracks address spaces that have used GRU contexts and flushes affected GRU chiplet TLB entries when the Linux MM invalidates virtual address ranges.

## Important APIs/Data Structures

- `gru_flush_tlb_range()` invalidates a range for all GRUs recorded in a `struct gru_mm_struct`.
- `gru_flush_all_tlb()` flushes an entire GRU chiplet TLB.
- `gru_register_mmu_notifier()` and `gru_drop_mmu_notifier()` attach/detach GRU MM tracking to the current `mm_struct`.
- `gru_mmuops` provides `invalidate_range_start`, `invalidate_range_end`, `alloc_notifier`, and `free_notifier` callbacks.
- TGH helpers select and lock a `struct gru_tlb_global_handle` for local or remote invalidation.

## Control Flow

When a Linux MM invalidation starts, `gru_invalidate_range_start()` increments `ms_range_active`, calls `gru_flush_tlb_range()`, and returns. The flush path walks `gms->ms_asidmap`, finds each GRU that has used the address space, and either issues a TGH invalidate for active context bitmaps or clears the ASID when no context is active. Range end decrements `ms_range_active` and wakes waiters.

TGH selection uses a per-local-CPU handle for same-blade GRUs and a randomized remote handle for off-blade GRUs. `gru_tgh_flush_init()` configures local/remote TGH partitioning based on blade CPU count.

## Dependencies

The file depends on Linux MMU notifier APIs, wait queues, atomics, SRCU-related MM infrastructure, and UV topology helpers. It uses `grutables.h` for GMS/GRU state, ASID macros, TGH accessors, stats, and handle locks.

## Integration Points

`grumain.c` registers a notifier when allocating a user GTS and updates `ms_asids[]` when contexts load/unload. TLB fault/dropin handling elsewhere can observe `ms_range_active` and wait on `ms_wait_queue`. Procfs reports counters incremented by this file, such as `mmu_invalidate_range`, `flush_tlb_gru_tgh`, and `flush_tlb_gru_zero_asid`.

## Risks

The file explicitly notes huge pages are not handled in `gru_flush_tlb_range()`. Clearing an ASID instead of issuing TGH invalidates trades immediate work for later TLB misses, so incorrect active-context tracking could either miss invalidation or over-flush. Remote TGH sharing uses a lock embedded in the hardware handle; failure to unlock would block future purges. `ms_range_active` must pair start/end callbacks or fault/dropin paths can wait incorrectly.

## Test/Build Signals

Build signals include compatibility with current `mmu_notifier_ops` signatures and GRU TGH instruction helpers. Runtime signals include increased flush counters during mmap/munmap/mprotect activity, correct wakeups after invalidation end, absence of stale translations after user memory changes, and successful whole-chiplet flushes during ASID wrap in `grumain.c`.
