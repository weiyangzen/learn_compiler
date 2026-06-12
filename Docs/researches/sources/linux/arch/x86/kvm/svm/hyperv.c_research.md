# Research: sources/linux/arch/x86/kvm/svm/hyperv.c

## Purpose
`hyperv.c` is a tiny SVM-specific bridge for Hyper-V enlightened nested virtualization. It provides the one concrete helper needed to synthesize a Hyper-V-defined nested VM exit after an L2 TLB flush operation.

## Important APIs/data structures
- The sole exported function is `svm_hv_inject_synthetic_vmexit_post_tlb_flush(struct kvm_vcpu *vcpu)`.
- It works on `struct vcpu_svm` and writes directly into `svm->vmcb->control`.
- It uses Hyper-V and SVM constants `HV_SVM_EXITCODE_ENL`, `HV_SVM_ENL_EXITCODE_TRAP_AFTER_FLUSH`, `SVM_EXIT_SW`, and then hands control to `nested_svm_vmexit()`.

## Control flow
- The helper converts a generic `struct kvm_vcpu` to `struct vcpu_svm`.
- It asserts at build time that the Hyper-V software-defined exit code matches AMD's reserved software exit slot.
- It programs the live VMCB exit fields with the Hyper-V enlightened exit code and the specific "trap after flush" reason.
- It immediately calls `nested_svm_vmexit(svm)` so the current nested guest exits to L1 as if hardware had produced that synthetic exit.

## Dependencies
- Includes only `hyperv.h`, which in turn pulls in Hyper-V and SVM declarations.
- Depends on nested SVM support because it delegates final exit handling to `nested_svm_vmexit()`.

## Integration points
- This function is wired into the SVM nested ops table indirectly through `hyperv.h` and `nested.c`.
- It is used when KVM emulates Hyper-V nested TLB-flush enlightenments and needs to surface the post-flush notification back to an enlightened L1 hypervisor.

## Risks
- The file is simple, but correctness depends on the constant mapping staying aligned with both AMD and Hyper-V definitions; the `BUILD_BUG_ON()` is there because a mismatch would silently produce the wrong nested exit semantics.
- It writes directly to the active VMCB, so it assumes it is being called in a nested context where `nested_svm_vmexit()` is valid.

## Test/build signals
- The main build signal is `BUILD_BUG_ON(HV_SVM_EXITCODE_ENL != SVM_EXIT_SW)`.
- There are no traces or runtime warnings in this file; validation is mostly structural and exercised through nested Hyper-V-on-SVM flows.
