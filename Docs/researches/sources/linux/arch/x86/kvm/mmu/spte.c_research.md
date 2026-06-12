# Research: sources/linux/arch/x86/kvm/mmu/spte.c

## Purpose
`spte.c` owns SPTE construction and global SPTE mask initialization for KVM x86 MMUs. It decides how leaf/non-leaf/MMIO SPTEs are encoded, when atomic updates are required, how access tracking and NX huge-page mitigation are represented, and how hardware-specific masks are initialized for shadow paging vs. EPT.

## Important APIs/data structures
- Global policy state includes `kvm_ad_enabled` plus the many `shadow_*` masks (`shadow_present_mask`, `shadow_dirty_mask`, `shadow_mmio_value`, `shadow_nonpresent_or_rsvd_mask`, etc.).
- `kvm_mmu_spte_module_init()` snapshots module params and initializes `kvm_host.maxphyaddr`.
- `make_spte()`, `make_small_spte()`, `make_huge_spte()`, `make_nonleaf_spte()`, `make_mmio_spte()`, and `mark_spte_for_access_track()` build SPTE encodings.
- `spte_needs_atomic_update()` identifies leaf SPTEs whose mutable bits require cmpxchg/xchg style updates.
- Mask configuration entry points are `kvm_mmu_set_mmio_spte_mask()`, `kvm_mmu_set_mmio_spte_value()`, `kvm_mmu_set_me_spte_mask()`, `kvm_mmu_set_ept_masks()`, and `kvm_mmu_reset_all_pte_masks()`.

## Control flow
- Module init captures whether userspace wanted MMIO caching and computes the raw host MAXPHYADDR, including MKTME/SME nuances.
- `make_spte()` synthesizes a leaf mapping from guest permissions, PFN, page size, A/D mode, dirty logging, memslot writability, memory type, MMIO/host-MMIO classification, and NX huge-page policy. It may mark memslot dirties and signal write-protection requirements back to the caller.
- `make_small_spte()` and `make_huge_spte()` translate between collapsed and split mappings while preserving executable/NX mitigation semantics.
- `mark_spte_for_access_track()` converts an A/D-disabled SPTE into an access-tracked non-present encoding by saving/restoring R/X bits in software-defined locations.
- Mask setter functions validate overlap constraints and can disable MMIO caching if the chosen encoding collides with reserved bits or `FROZEN_SPTE`.

## Dependencies
- Uses MMU helpers from `mmu.h`/`mmu_internal.h`, x86 hooks in `x86.h`, and host physical-memory info from `asm/e820/api.h`, `asm/memtype.h`, and VMX definitions.
- Depends on page-level helpers such as `mmu_try_to_unsync_pages()`, `mark_page_dirty_in_slot()`, `kvm_x86_call(get_mt_mask)`, and `kvm_make_all_cpus_request()`.

## Integration points
- Called by both shadow MMU (`paging_tmpl.h`) and TDP MMU (`tdp_mmu.c`) when populating or transforming SPTEs.
- Exposes global encoding state consumed heavily by `spte.h` inline helpers and by TDP atomic-update logic.
- Host-MMIO tracking feeds back into root state (`has_mapped_host_mmio`) and forces vCPU requests to mitigate buffer issues.

## Risks
- SPTE encoding is extremely space-constrained; bit collisions between MMIO encodings, A/D state, writability bits, and L1TF mitigation would be catastrophic.
- `make_spte()` mixes many policy decisions; regressions can appear as wrong permissions, stale dirty/accessed state, or incorrect MMIO caching.
- Mask setters intentionally disable features instead of partially accepting unsafe encodings, so callers must handle reduced capability.

## Test/build signals
- Heavy use of `static_assert`, `WARN_ON`, `WARN_ONCE`, and `KVM_BUG_ON` validates bit-layout invariants at build and runtime.
- Exports several symbols for KVM-internal vendor code, showing this file is the canonical mask/encoding authority.
- Module parameter `mmio_caching` and runtime traces around MMIO SPTE creation provide operational visibility.
