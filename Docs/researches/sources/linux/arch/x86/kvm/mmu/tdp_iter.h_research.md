# Research: sources/linux/arch/x86/kvm/mmu/tdp_iter.h

## Purpose
`tdp_iter.h` defines the TDP MMU iterator state and the low-level SPTE read/write helpers used during lockless or shared-lock TDP walks. It is the contract layer between generic TDP traversal code and callers that need atomic SPTE updates.

## Important APIs/data structures
- `struct tdp_iter` stores traversal position (`gfn`, `level`, `sptep`, `old_spte`), root/min-level metadata, path stack, ASID, and yield bookkeeping.
- Inline SPTE primitives: `kvm_tdp_mmu_read_spte()`, `kvm_tdp_mmu_write_spte_atomic()`, `tdp_mmu_clear_spte_bits_atomic()`, `__kvm_tdp_mmu_write_spte()`, `kvm_tdp_mmu_spte_need_atomic_update()`, `kvm_tdp_mmu_write_spte()`, and `tdp_mmu_clear_spte_bits()`.
- Iteration macros `for_each_tdp_pte_min_level()`, `for_each_tdp_pte_min_level_all()`, and `for_each_tdp_pte()` provide range-based loops.

## Control flow
- Atomic-update selection is decided by `kvm_tdp_mmu_spte_need_atomic_update()`: shadow-present leaf SPTEs with volatile bits must be updated via `xchg`/atomic fetch-and to avoid losing accessed/dirty or fast-page-fault updates.
- Non-atomic writes go through `WRITE_ONCE` only when the SPTE is safe to overwrite directly.
- Iteration macros initialize `tdp_iter` and repeatedly call `tdp_iter_next()` until the walk exits the target range.

## Dependencies
- Requires `spte.h` for presence/leaf checks and `spte_needs_atomic_update()`.
- Depends on RCU-protected TDP SPT pointers and `linux/kvm_host.h` types.

## Integration points
- Used throughout `tdp_mmu.c` for all tree walks and SPTE mutation paths.
- Bridges the generic iterator with the SPTE encoding/invariant logic in `spte.h`.

## Risks
- The atomicity contract is subtle: using a direct store when `spte_needs_atomic_update()` is true could drop dirty or access-track state.
- The macros hide substantial traversal behavior; callers must understand min-level vs. end-range semantics.

## Test/build signals
- `KVM_MMU_WARN_ON(is_ept_ve_possible(new_spte))` guards against generating invalid VE-capable encodings during TDP writes.
- The comments explicitly document the RCU/TLB assumptions behind lockless walks and atomic mutation.
