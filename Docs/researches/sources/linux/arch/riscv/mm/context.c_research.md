# Research: sources/linux/arch/riscv/mm/context.c

## Purpose
Implements SATP context/ASID allocation, mm switch handling, and deferred icache flush execution on context switch.

## Important APIs/data structures
- Static key `use_asid_allocator`, `current_version`, `context_asid_map`, and per-CPU `active_context` / `reserved_context`.
- `set_mm_asid()`, `set_mm_noasid()`, `switch_mm()`, and boot-time `asids_init()`.
- `flush_icache_deferred()` consumes `mm->context.icache_stale_mask`.

## Control flow
- Boot-time ASID detection writes `SATP` to measure supported ASID bits, flushes the local TLB, and enables the allocator only if there are enough ASIDs relative to CPU count.
- On context rollover, `__flush_context()` rebuilds the used-ASID map from active/reserved per-CPU state and marks all CPUs for deferred TLB flush.
- `set_mm_asid()` tries a lockless fast path when the current version is unchanged; otherwise it allocates or reuses an ASID under `context_lock`, writes `SATP`, and conditionally flushes the local TLB.
- `switch_mm()` updates CPU membership in the mm, switches address spaces, then performs any deferred icache flush for the new mm.

## Dependencies
- TLB flush helpers, SATP encoding, cpumasks, static keys, and switch_to icache policy helpers.
- `cacheflush.c` supplies the stale-mask producer side.

## Integration points
- Core architecture `switch_mm` backend used by the scheduler.
- Interacts with process page tables, TLB management, and per-mm icache coherency state.

## Risks
- ASID rollover correctness depends on preserving reserved contexts for CPUs that have not switched again after rollover.
- Lockless fast-path reasoning is subtle and tied to version ordering assumptions.
- Mis-synchronization with deferred icache flushes would expose stale instructions after migration.

## Test/build signals
- Boot log indicates whether ASID allocation is enabled and with how many bits.
- Runtime signals include stable context switching, no stale translations across rollover, and correct icache behavior under SMP migrations.
