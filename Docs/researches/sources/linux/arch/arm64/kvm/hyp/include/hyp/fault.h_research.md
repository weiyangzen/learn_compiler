# Research: sources/linux/arch/arm64/kvm/hyp/include/hyp/fault.h

## Purpose
This header computes KVM fault metadata for guest memory aborts, including whether `HPFAR_EL2` is trustworthy or needs to be reconstructed through an address translation.

## Important APIs/Data Structures
- Core helpers are `__fault_safe_to_translate()`, `__translate_far_to_hpfar()`, `__hpfar_valid()`, and `__get_fault_info()`.
- The destination structure is `struct kvm_vcpu_fault_info`.

## Control Flow
- `__get_fault_info()` records `FAR_EL2`, then decides whether `HPFAR_EL2` is directly valid, unsafe to reconstruct, or must be derived by an `AT` translation.
- `__translate_far_to_hpfar()` temporarily saves `PAR_EL1`, performs an EL1 translation, reads the result, restores `PAR_EL1`, and converts the result to HPFAR format.
- Successful paths mark the stored `hpfar_el2` as valid by setting `HPFAR_EL2_NS`.

## Dependencies
- Uses ESR fault-status helpers, the KVM `__kvm_at()` translation helper, and ARM erratum capability checks.
- Depends on `asm/kvm_asm.h`, `asm/kvm_hyp.h`, and `asm/kvm_mmu.h`.

## Integration Points
- `hyp/include/hyp/switch.h` calls `__get_fault_info()` during abort handling before host-side `handle_exit.c` processes the trap.
- Higher layers later inspect `vcpu->arch.fault` for MMIO, vgic, or userspace fault resolution.

## Risks
- Misclassifying `HPFAR_EL2` validity can attribute a fault to the wrong IPA.
- The translation fallback intentionally avoids unsafe SEA/SECC/invalid-FAR cases; weakening those guards would be incorrect.

## Test/Build Signals
- Behavior is guarded by architectural feature/erratum checks rather than explicit asserts.
- Validation mainly comes from guest abort handling correctness, especially with stage-1 permission faults and hardware errata.
