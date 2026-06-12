# Research: sources/linux/arch/x86/kvm/mmu/tdp_mmu.c

## Purpose
`tdp_mmu.c` is the core implementation of KVM’s two-dimensional paging MMU for x86. It manages TDP roots, allocates and frees shadow page-table pages, handles TDP faults, zaps and invalidates mappings, ages and write-protects SPTEs, clears dirty state, splits and recovers huge pages, and supports mirrored/private roots for TDX-like flows.

## Important APIs/data structures
- Root lifecycle: `kvm_mmu_init_tdp_mmu()`, `kvm_mmu_uninit_tdp_mmu()`, `kvm_tdp_mmu_alloc_root()`, `kvm_tdp_mmu_put_root()`, `kvm_tdp_mmu_invalidate_roots()`, `kvm_tdp_mmu_zap_invalidated_roots()`, `kvm_tdp_mmu_zap_all()`.
- SP/page allocation and accounting: `tdp_mmu_alloc_sp()`, `tdp_mmu_free_sp()`, `tdp_mmu_free_sp_rcu_callback()`, `tdp_account_mmu_page()`, `tdp_unaccount_mmu_page()`, `tdp_mmu_unlink_sp()`.
- Change processing: `handle_changed_spte()`, `handle_removed_pt()`, `tdp_mmu_set_spte()`, `tdp_mmu_set_spte_atomic()`, `tdp_mmu_link_sp()`.
- Fault handling and map path: `kvm_tdp_mmu_map()`, `tdp_mmu_map_handle_target_level()`, `tdp_mmu_split_huge_page()`.
- Range operations: `kvm_tdp_mmu_unmap_gfn_range()`, `kvm_tdp_mmu_age_gfn_range()`, `kvm_tdp_mmu_test_age_gfn()`, `kvm_tdp_mmu_wrprot_slot()`, `kvm_tdp_mmu_clear_dirty_slot()`, `kvm_tdp_mmu_clear_dirty_pt_masked()`, `kvm_tdp_mmu_recover_huge_pages()`, `kvm_tdp_mmu_write_protect_gfn()`, `kvm_tdp_mmu_try_split_huge_pages()`, `kvm_tdp_mmu_get_walk()`, and `kvm_tdp_mmu_fast_pf_get_last_sptep()`.
- Key state includes the VM-wide root list `kvm->arch.tdp_mmu_roots`, root refcount `tdp_mmu_root_count`, invalidation flags, and per-page metadata in `struct kvm_mmu_page`.

## Control flow
- VM init sets up the root list and spinlock; teardown invalidates all valid roots, zaps them, and waits for deferred RCU frees.
- Root allocation first looks for a matching valid root under `mmu_lock`, then serializes on `tdp_mmu_pages_lock` before creating a new root with two refs: one for the vCPU and one held by TDP until invalidation.
- SPTE changes funnel through `handle_changed_spte()`, which updates stats, validates leaf PFN replacement rules, recursively reclaims detached child page tables, and coordinates mirrored-root external page-table operations.
- Fault handling (`kvm_tdp_mmu_map()`) walks from the appropriate direct or mirror root, splits huge mappings or allocates/link child PTs as needed, and finally installs either a leaf SPTE or MMIO SPTE at the goal level.
- Zapping has two modes: whole-root zapping with multi-pass granularity and leaf-range zapping for notifier-driven invalidation. Shared-lock paths use atomic `FROZEN_SPTE` transitions and may yield/restart.
- Aging, dirty clearing, and write protection all iterate over leaves and mutate SPTE bits atomically while honoring A/D-disabled and write-protect-only modes.
- Huge-page management supports both splitting large mappings down to a target level and later recovering them by detecting collapsible child ranges.

## Dependencies
- Relies on `tdp_iter.h` traversal helpers, `spte.h` SPTE semantics, `mmu.h`/`mmu_internal.h` allocation and policy helpers, and vendor hooks through `kvm_x86_call()` for mirrored/external page tables.
- Uses RCU extensively so detached TDP PT pages remain readable during lockless/shared walks.
- Integrates with MMU notifier style flows, remote TLB flush routines, tracepoints, and common dirty/access tracking helpers.

## Integration points
- This file is the TDP backend for KVM’s x86 MMU and is selected when `fault->is_tdp` paths are active.
- Root invalidation and range-zap functions are called from memslot update / notifier paths.
- Fast page fault, dirty logging, huge-page policy, TDX mirrored roots, and GFN aging all route through this implementation.

## Risks
- The shared-lock/RCU design is subtle; bugs in atomic SPTE transitions or root refcounting can become use-after-free or lost-dirty-bit issues.
- `handle_changed_spte()` deliberately `BUG()`s if a present leaf is replaced by another present leaf with a different PFN, reflecting a high-confidence corruption invariant.
- Mirrored-root handling adds a second page-table world; failures intentionally leak external pages rather than touch encrypted memory unsafely.
- Yield/restart logic must preserve forward progress while holding/not holding `mmu_lock` in different modes.

## Test/build signals
- Extensive `lockdep_assert_*`, `KVM_BUG_ON`, `WARN_ON_ONCE`, and tracepoints (`trace_kvm_tdp_mmu_spte_changed`, `trace_kvm_mmu_split_huge_page`, etc.) provide strong runtime validation.
- `CONFIG_KVM_PROVE_MMU` adds page-accounting assertions and alternate zap granularity behavior to stress invariants.
- Clear separation of shared vs. exclusive lock paths is documented in comments and encoded in helpers like `tdp_mmu_iter_cond_resched()`.
