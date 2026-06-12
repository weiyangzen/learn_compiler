# Research: sources/linux/arch/sparc/include/asm/mmu_context_64.h

## Purpose
Implements SPARC64 address-space switching policy, TSB context updates, MMU context allocation hooks, and ADI context-switch side effects.

## Important APIs/Data Structures
- Globals: `ctx_alloc_lock`, `tlb_context_cache`, `mmu_context_bmap`, and per-CPU `per_cpu_secondary_mm`.
- Lifecycle hooks: `get_new_mmu_context`, `init_new_context`, `destroy_context`.
- TSB helpers: `__tsb_context_switch`, `tsb_context_switch_ctx`, `tsb_grow`, `smp_tsb_sync`.
- TLB helper `__flush_tlb_mm`.
- Inline `switch_mm`, `arch_start_context_switch`, `finish_arch_post_lock_switch`, and `mm_untag_mask`.

## Control Flow
`switch_mm` records the mm on the local CPU, ensures the context is valid or allocates a new one, performs a TSB context switch unconditionally, then flushes the secondary context if the CPU has not run that mm before. The pre/post lock-switch hooks save and restore ADI-related `%mcdper` state around task switches.

## Dependencies
- Includes spinlocks, MM/scheduler/SMP headers, `asm/spitfire.h`, `asm/adi_64.h`, and percpu support.
- Depends heavily on `mmu_64.h` context encoding and TSB structures.

## Integration Points
The scheduler, TLB shootdown code, TSB growth logic, and ADI-enabled process execution all rely on this file.

## Risks
This is one of the most correctness-sensitive headers in the set. The comments explicitly describe a stale-TSB race that the unconditional switch avoids; changing that policy would risk subtle SMP translation bugs.

## Test/Build Signals
Build signal is successful SPARC64 MM/scheduler compilation. Runtime signals are stable SMP context switching, correct TLB behavior after TSB growth, and preserved ADI state across task switches.
