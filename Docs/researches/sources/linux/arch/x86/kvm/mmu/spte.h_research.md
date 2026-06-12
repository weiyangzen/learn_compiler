# Research: sources/linux/arch/x86/kvm/mmu/spte.h

## Purpose
`spte.h` defines the x86 KVM SPTE format and the inline helpers used throughout the MMU code to interpret and manipulate SPTEs. It documents the software-only bits KVM overlays on hardware PTEs and centralizes invariants for presence, writability, access tracking, MMIO generation tagging, and TDP-specific states like `FROZEN_SPTE`.

## Important APIs/data structures
- Core masks and encodings: `SPTE_MMU_PRESENT_MASK`, `SPTE_TDP_AD_*`, `SPTE_BASE_ADDR_MASK`, `DEFAULT_SPTE_*_WRITABLE`, `EPT_SPTE_*_WRITABLE`, MMIO generation masks, `SHADOW_NONPRESENT_VALUE`, and `FROZEN_SPTE`.
- Extern globals exported from `spte.c`: `shadow_*` masks, `kvm_ad_enabled`, and L1TF mitigation masks.
- Inline helpers include `is_shadow_present_pte()`, `is_mmio_spte()`, `spte_ad_enabled()`, `is_access_track_spte()`, `is_last_spte()`, `is_executable_pte()`, `spte_to_pfn()`, `is_accessed_spte()`, `is_writable_pte()`, `is_mmu_writable_spte()`, `is_access_allowed()`, `leaf_spte_change_needs_tlb_flush()`, and `restore_acc_track_spte()`.
- Address conversion helpers: `to_shadow_page()`, `spte_to_child_sp()`, `sptep_to_sp()`, `root_to_sp()`, `kvm_mmu_get_dummy_root()`, and mirror/host-MMIO helpers.

## Control flow
- This file is mostly declarative, but the inline helpers encode key policy:
- Presence checks use `SPTE_MMU_PRESENT_MASK` instead of raw hardware present bits so MMIO SPTEs can be non-present in KVM terms.
- Writability invariants distinguish guest-writable, MMU-write-protected, and host-readonly mappings using the `shadow_mmu_writable_mask` and `shadow_host_writable_mask` combination.
- Access tracking restores or preserves hidden R/X bits when toggling A/D-disabled SPTEs between tracked and normal states.
- TLB flush decisions for leaf changes are centralized in `leaf_spte_change_needs_tlb_flush()`.

## Dependencies
- Requires VMX/EPT bit definitions and MMU internal types from `mmu.h` and `mmu_internal.h`.
- Consumed by both legacy shadow MMU and TDP MMU code.

## Integration points
- Serves as the common SPTE contract for `spte.c`, `tdp_iter.h`, `tdp_mmu.c`, and the paging template.
- `root_to_sp()` and related helpers bridge between raw HPA/root values and `struct kvm_mmu_page`.
- MMIO generation helpers coordinate with memslot generation checks elsewhere in the MMU.

## Risks
- Inline helpers are widely relied on for correctness; a semantic change here has broad blast radius.
- The encoded writable-state truth table is subtle; violating it can break dirty logging, shadow page syncing, or readonly enforcement.
- `FROZEN_SPTE` must never collide with valid MMIO or present encodings.

## Test/build signals
- Numerous `static_assert` checks protect bitfield layout assumptions.
- Helper-level warnings (`KVM_MMU_WARN_ON`, `WARN_ONCE`) catch invalid SPTE state transitions.
- The extensive comments are effectively part of the contract and document why certain flush and atomicity rules exist.
