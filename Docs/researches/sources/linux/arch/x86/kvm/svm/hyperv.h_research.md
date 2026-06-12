# Research: sources/linux/arch/x86/kvm/svm/hyperv.h

## Purpose
`hyperv.h` collects the SVM-side inline helpers that connect generic Hyper-V support with nested SVM state. It mainly exposes nested VM/VP identifier propagation and detection of Hyper-V L2 TLB flush hypercalls, while compiling away to stubs when Hyper-V support is disabled.

## Important APIs/data structures
- `nested_svm_hv_update_vm_vp_ids(struct kvm_vcpu *vcpu)` copies Hyper-V Enlightened VMCB identity data into `struct kvm_vcpu_hv`.
- `nested_svm_l2_tlb_flush_enabled(struct kvm_vcpu *vcpu)` checks whether nested flush hypercalls are enabled by both the VMCB enlightenments and the VP assist page.
- `nested_svm_is_l2_tlb_flush_hcall(struct kvm_vcpu *vcpu)` combines CPUID advertisement, enablement state, and hypercall decoding to decide whether a VMMCALL should be treated as a Hyper-V L2 TLB flush request.
- `svm_hv_inject_synthetic_vmexit_post_tlb_flush(struct kvm_vcpu *vcpu)` is declared here and stubbed out when `CONFIG_KVM_HYPERV` is off.
- Core structures involved are `struct vcpu_svm`, `struct hv_vmcb_enlightenments`, and `struct kvm_vcpu_hv`.

## Control flow
- Under `CONFIG_KVM_HYPERV`, `nested_svm_hv_update_vm_vp_ids()` fetches the nested Enlightened VMCB fields from `svm->nested.ctl.hv_enlightenments`, looks up the Hyper-V per-vCPU state, and updates the partition assist GPA plus VM/VP IDs if Hyper-V state exists.
- `nested_svm_l2_tlb_flush_enabled()` short-circuits false if the vCPU lacks Hyper-V state, if the Enlightened VMCB does not advertise nested flush hypercalls, or if the VP assist page does not allow direct hypercalls.
- `nested_svm_is_l2_tlb_flush_hcall()` adds two more gates: guest CPUID must advertise the Hyper-V L2 TLB flush feature, and the current hypercall must decode as a Hyper-V TLB flush hypercall.
- Without `CONFIG_KVM_HYPERV`, all helpers become no-op or false-returning stubs so SVM nested code can call them unconditionally.

## Dependencies
- Includes `<asm/mshyperv.h>` plus the generic KVM Hyper-V header `../hyperv.h`.
- Includes `svm.h` to reach SVM nested control state.
- Depends on generic helpers such as `to_hv_vcpu()`, `guest_hv_cpuid_has_l2_tlb_flush()`, and `kvm_hv_is_tlb_flush_hcall()`.

## Integration points
- `nested.c` uses these helpers during nested VMRUN preparation and special-exit handling.
- The header is the contract boundary between SVM nested code and the generic Hyper-V emulation layer, especially for Enlightened VMCB state propagation.
- The stubbed design allows the rest of the SVM nested code to avoid `#ifdef` clutter beyond this header.

## Risks
- The helpers trust the Enlightened VMCB cached in `svm->nested.ctl`; stale cache state would misroute VM/VP identifiers or misclassify Hyper-V hypercalls.
- The enablement logic is intentionally conjunctive. Missing any one flag disables the fast path, which is safe but may silently fall back to slower generic handling.
- Header-only logic is easy to miss in reviews because there is no separate translation unit; mistakes here alter nested Hyper-V behavior widely.

## Test/build signals
- The main signal is the compile-time split on `CONFIG_KVM_HYPERV`.
- There are no traces or warnings here; behavior is validated indirectly by nested Hyper-V flows in `nested.c` and `hyperv.c`.
