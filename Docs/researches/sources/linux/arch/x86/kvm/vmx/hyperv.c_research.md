# Research: sources/linux/arch/x86/kvm/vmx/hyperv.c

## Purpose
This file implements the VMX-side Hyper-V nested virtualization hooks for Enlightened VMCS (eVMCS). It exposes the current eVMCS pointer/version, filters VMX control MSRs down to what eVMCS can represent, validates eVMCS-backed control fields, enables eVMCS for a vCPU, and supports Hyper-V-specific TLB-flush exit behavior.

## Important APIs/Data Structures
- `nested_get_evmptr(struct kvm_vcpu *vcpu)`: returns the guest-selected enlightened VMCS GPA or an invalid sentinel when Hyper-V assist-page state disallows it.
- `nested_get_evmcs_version(struct kvm_vcpu *vcpu)`: reports the supported eVMCS version range when VMX and eVMCS are available.
- `nested_evmcs_filter_control_msr(...)`: masks a VMX control MSR so the guest only sees features representable in KVM's eVMCS implementation.
- `nested_evmcs_check_controls(struct vmcs12 *vmcs12)`: validates VM-entry, VM-exit, pin-based, primary/secondary execution, and VMFUNC controls against eVMCS-supported masks.
- `nested_enable_evmcs(...)`: flips `vmx->nested.enlightened_vmcs_enabled` and optionally returns the negotiated version.
- `nested_evmcs_l2_tlb_flush_enabled(...)`: checks Hyper-V enlightenment state to determine whether direct hypercall nested TLB flush is enabled.
- `vmx_hv_inject_synthetic_vmexit_post_tlb_flush(...)`: injects Hyper-V's synthetic post-flush VM-exit reason into nested VMX.
- Internal enums `evmcs_revision` and `evmcs_ctrl_type`, plus `evmcs_supported_ctrls`, encode the supported control-bit matrices for the current eVMCS revision.

## Control Flow
- `nested_get_evmptr()` rejects use if `kvm_hv_get_assist_page(vcpu)` signals an unavailable assist page or if `vp_assist_page.enlighten_vmentry` is clear; otherwise it returns `current_nested_vmcs`.
- `nested_get_evmcs_version()` checks host VMX capability and, for a concrete vCPU, whether enlightened VMCS has been enabled before returning a version range encoded as `max<<8 | min`.
- `nested_evmcs_filter_control_msr()` switches on the queried MSR index, picks the correct supported control mask, applies a special PERF_GLOBAL_CTRL quirk for Windows guests, and rewrites the low/high halves of the MSR data in place.
- `nested_evmcs_check_controls()` performs a sequence of consistency checks and returns `-EINVAL` at the first unsupported control bit, using the `CC` macro to tag nested-vmentry consistency failures.
- `nested_evmcs_l2_tlb_flush_enabled()` requires an HV vCPU context, a mapped `hv_evmcs`, the eVMCS nested flush hypercall enlightenment bit, and the VP assist-page `directhypercall` feature.
- `vmx_hv_inject_synthetic_vmexit_post_tlb_flush()` funnels the condition into `nested_vmx_vmexit(...)`.

## Dependencies
- Includes Linux core headers and VMX/nested headers: `"x86.h"`, `"../cpuid.h"`, `"hyperv.h"`, `"nested.h"`, `"vmcs.h"`, `"vmx.h"`, and `"trace.h"`.
- Depends on Hyper-V per-vCPU state via `to_hv_vcpu(vcpu)`, assist-page fields, Hyper-V CPUID cache bits, and `struct hv_enlightened_vmcs`.
- Uses eVMCS capability macros from `hyperv_evmcs.h` transitively through `hyperv.h`.
- Integrates with nested VMX machinery via `nested_vmx_vmexit(...)` and `struct vmcs12`.

## Integration Points
- Acts as the policy layer between KVM's nested VMX implementation and Hyper-V's paravirtualized nested virtualization protocol.
- The control-MSR filter is used when exposing VMX capability MSRs to an L1 Hyper-V guest so that L1 only sees controls that fit the eVMCS representation.
- Validation hooks constrain nested VM-entry state before KVM attempts to run L2 with enlightened VMCS enabled.
- The synthetic VM-exit helper couples Hyper-V's TLB-flush enlightenment to KVM's nested VM-exit path.

## Risks
- Control-mask mistakes can expose VMX features that eVMCS cannot encode, leading to malformed nested state or guest-visible failures.
- The PERF_GLOBAL_CTRL quirk is guest-behavior-driven; regressing it could break specific Windows Hyper-V guests even if the raw control bits look legal.
- Sentinel values such as `EVMPTR_INVALID` and assist-page gating are subtle protocol rules; misuse would desynchronize KVM and the guest's nested-VMX expectations.
- Validation currently assumes a single legacy eVMCS revision; future version support would need careful extension of the control matrix.

## Test/Build Signals
- Build signal: successful compilation when `CONFIG_KVM_HYPERV` and nested VMX support are enabled.
- Runtime signal: Hyper-V nested guests should negotiate eVMCS successfully, read sane filtered VMX MSRs, and avoid consistency-check failures on legal control combinations.
- TLB-flush enlightenment behavior and synthetic post-flush exits are indirect runtime signals, not covered by file-local tests.
