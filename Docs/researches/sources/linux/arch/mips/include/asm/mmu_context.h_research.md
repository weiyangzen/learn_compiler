# Research: sources/linux/arch/mips/include/asm/mmu_context.h

## Purpose
This header implements core MMU-context lifecycle and switch logic for MIPS. It covers TLB-miss handler setup, ASID/MMID bookkeeping, context initialization, `switch_mm()`, and context dropping/invalidation behavior.

## Important APIs/data structures
- TLB miss setup helpers/macros: `htw_set_pwbase()`, `TLBMISS_HANDLER_SETUP_PGD`, `TLBMISS_HANDLER_RESTORE`, `TLBMISS_HANDLER_SETUP`.
- Context helpers: `asid_version_mask()`, `asid_first_version()`, `cpu_context()`, `set_cpu_context()`, `cpu_asid()`.
- Externals: `get_new_mmu_context()`, `check_mmu_context()`, `check_switch_mmu_context()`, `pgd_current[]`, `tlbmiss_handler_setup_pgd()`.
- Lifecycle functions: `init_new_context()`, `switch_mm()`, `destroy_context()`, `drop_mmu_context()`.
- `MMID_KERNEL_WIRED`: reserved MMID for kernel wired TLB entries.

## Control flow
1. New `mm_struct`s call `init_new_context()`, zeroing ASID/MMID state and initializing emulation bookkeeping.
2. TLB miss setup macros establish the current PGD and context register state for fast refill handlers.
3. `switch_mm()` disables interrupts, stops hardware table walk, validates/updates the next context, moves the CPU between `mm_cpumask`s, restarts HTW, and restores interrupts.
4. `drop_mmu_context()` branches by current context mode:
   - no-op if no context exists,
   - global GINVT invalidation for MMID systems,
   - ASID rollover if the mm is active on this CPU,
   - otherwise clear the saved context for later reallocation.
5. `destroy_context()` delegates cleanup to `dsemul_mm_cleanup()`.

## Dependencies
- Includes scheduler, MM, SMP, slab, barriers, cache flush, `dsemul`, `ginvt`, hazards, and TLB flush headers plus `asm-generic/mm_hooks.h`.
- Uses CPU feature predicates such as `cpu_has_htw` and `cpu_has_mmid`.

## Integration points
- Central to process address-space switching, TLB miss handling, wired entry management, and delayed-slot emulation cleanup.
- Interacts with hardware table walk, CP0 context registers, global invalidation instructions, and generic `mmu_context` hooks.

## Risks
- This file sits on a critical path; mistakes can break process isolation or TLB consistency.
- The MMID invalidation path temporarily rewrites `memorymapid` and depends on precise hazards/synchronization.
- `switch_mm()` assumes interrupt masking plus `mm_cpumask` updates are sufficient to coordinate TLB shootdown expectations.

## Test/build signals
- Build signal is successful compilation under multiple MIPS MMU configurations, including PGD-in-context and MMID-enabled variants.
- Runtime signals include correct address-space switching, valid TLB refills, reliable shootdown behavior, and absence of stale mappings.
