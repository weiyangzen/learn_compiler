# Research: sources/linux/arch/mips/mm/context.c

## Purpose
This file manages MMU context allocation on MIPS, covering both classic per-CPU ASIDs and newer global MMIDs with generation rollover handling.

## Important APIs/Data Structures
Key APIs are `get_new_mmu_context()`, `check_mmu_context()`, `check_switch_mmu_context()`, and the early-init allocator setup in `mmid_init()`. Important state includes `mmid_version`, `mmid_map`, `reserved_mmids`, `tlb_flush_pending`, and the `cpu_mmid_lock` that serializes slow-path MMID allocation.

## Control Flow
The ASID path simply bumps a per-CPU ASID generation and flushes the local TLB when it wraps. The MMID path is subtler: `check_switch_mmu_context()` tries a lockless fast-path update of the CPU's active MMID, falls back to the spinlocked allocator when the generation is stale or a rollover races, triggers `flush_context()` when no MMIDs remain, and coordinates deferred per-CPU TLB invalidation through `tlb_flush_pending` and shared-FTLB checks.

## Dependencies
It depends on MIPS MMU-context helpers, per-CPU CPU-data storage, CP0 write helpers, and TLB invalidation primitives provided elsewhere in the architecture code. Visible compile-time dependencies include `<linux/atomic.h>`, `<linux/mmu_context.h>`, `<linux/percpu.h>`, `<linux/spinlock.h>`.

## Integration Points
This file is called from MIPS context-switch and TLB-miss setup paths, writes the current MMID/ASID into CP0 state, and feeds `TLBMISS_HANDLER_SETUP_PGD(mm->pgd)` so that low-level TLB handlers see the right page directory.

## Risks
The risks are mostly concurrency and memory ordering. The MMID fast path relies on subtle ordering guarantees between atomic read-modify-write operations, reserved-MMID tracking, and deferred TLB flushes; a mistake there would manifest as stale address-space entries surviving a rollover.

## Test/Build Signals
Build signals are successful early-init registration and linkage against the MMU-context support macros. Runtime signals include the `MMID allocator initialised` boot log on MMID-capable CPUs and correct context-switch behavior under heavy process churn or ASID/MMID rollover.
