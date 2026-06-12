# Research: sources/linux/arch/x86/kvm/svm/svm_onhyperv.h

## Purpose
`svm_onhyperv.h` provides inline Hyper-V-specific helpers for the SVM backend and a stubbed fallback when Hyper-V support is not built. It hides config-dependent details of VMCB enlightenment initialization, dirty tracking, VP ID updates, and capability checks.

## Important APIs and data structures
- `svm_hv_hardware_setup()`: declared here and implemented in `svm_onhyperv.c`; it performs one-time Hyper-V integration during SVM hardware setup.
- `svm_hv_is_enlightened_tlb_enabled(struct kvm_vcpu *vcpu)`: checks whether Hyper-V nested enlightened TLB support is both advertised by the host and enabled in the current vCPU’s VMCB enlightenment control.
- `svm_hv_init_vmcb(struct vmcb *vmcb)`: initializes Hyper-V enlightenment bits inside a newly prepared VMCB. It can enable enlightened NPT TLB and MSR bitmap support.
- `svm_hv_vmcb_dirty_nested_enlightenments(struct kvm_vcpu *vcpu)`: marks the Hyper-V enlightenment block dirty when the enlightened MSR bitmap path is active.
- `svm_hv_update_vp_id(struct vmcb *vmcb, struct kvm_vcpu *vcpu)`: synchronizes the Hyper-V VP index into the VMCB and dirties the enlightenment block on change.
- `struct hv_vmcb_enlightenments`: embedded in the VMCB control area and treated as occupying the `reserved_sw[32]` space; a `BUILD_BUG_ON` enforces that size equivalence.

## Control flow
- Under `CONFIG_HYPERV`, inline helpers execute real logic and directly reach into `vmcb->control.hv_enlightenments`.
- `svm_hv_init_vmcb()` runs during VMCB initialization and opportunistically sets feature bits based on `npt_enabled` and `ms_hyperv.nested_features`.
- `svm_hv_vmcb_dirty_nested_enlightenments()` is a targeted dirtying hook used when software changes nested enlightenment content that hardware must observe on the next guest entry.
- `svm_hv_update_vp_id()` compares the current VMCB’s `hv_vp_id` against `kvm_hv_get_vpindex(vcpu)` and only dirties the VMCB if the value changed.
- Without `CONFIG_HYPERV`, every helper collapses to an inert stub that returns false or does nothing, allowing the rest of the SVM code to call these APIs unconditionally.

## Dependencies
- `asm/mshyperv.h` for Hyper-V feature flags and global state.
- When Hyper-V is enabled: `kvm_onhyperv.h` and `svm/hyperv.h`.
- SVM-local helpers/types such as `to_svm()`, `vmcb_mark_dirty()`, `HV_VMCB_NESTED_ENLIGHTENMENTS`, and global `npt_enabled`.

## Integration points
- `svm.c` can include this header and call the helpers without wrapping every call site in `#ifdef CONFIG_HYPERV`.
- The VMCB control area definition in the SVM structures must maintain a layout compatible with `struct hv_vmcb_enlightenments`; the local `BUILD_BUG_ON` is an explicit integration contract.
- `svm_onhyperv.c` supplies the non-inline hardware-setup routine, while this header covers the per-VMCB/per-vCPU fast paths.

## Risks
- The helpers rely on exact layout aliasing between `reserved_sw[32]` and `hv_vmcb_enlightenments`; any upstream structure drift breaks this contract.
- Silent stubbing under `!CONFIG_HYPERV` is convenient but can mask missing feature enablement during review if callers assume Hyper-V logic actually ran.
- Dirty-bit management is selective. If future code mutates additional enlightenment fields without calling `vmcb_mark_dirty()`, Hyper-V may observe stale VMCB metadata.

## Test/build signals
- The `BUILD_BUG_ON(sizeof(vmcb->control.hv_enlightenments) != sizeof(vmcb->control.reserved_sw))` is the strongest direct build signal in this header.
- Successful builds with and without `CONFIG_HYPERV` validate both the real-helper path and the no-op stub path.
- Runtime behavior is indirectly observable through the TLB flush behavior and logs produced by `svm_hv_hardware_setup()` in `svm_onhyperv.c`.
